> [Tilbake til oversikten](liste_properties)

### [[laereplan-referanse|http://psi.udir.no/ontologi/kl06/laereplan-referanse]]
* **@no:** læreplan-referanse
* **@en:** curriculum reference
* **Defininsjon@no:**<br>Egenskap for "opplaeringsfag" for å angi kobling til læreplan (array)
* **Definition@en:**<br>Property for "opplaeringsfag" (teaching subject) to indicate link to curriculum (array)
* **Domain:** [[opplaeringsfag|type_opplaeringsfag]]
* **Range:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]



### [[laereplan-struktur|http://psi.udir.no/ontologi/kl06/laereplan-struktur]]
* **@no:** læreplanstruktur
* **@en:** curriculum-structure
* **Defininsjon@no:**<br>genskap for læreplan (lk20) for å angi om hvilken struktur den følger (foreløpig) enten "vanlig" (strukturert etter årstrinn/fag) eller "modulstrukturert" (strukturert etter angitte moduler)
* **Definition@en:**<br>Curriculum property (lk20) to indicate which structure it follows (currently) either "regular" (structured by year level/subject) or "module structured" (structured by specified modules)
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** [[laereplanstruktur|type_laereplanstruktur]]



### [[loepstype-kryssloep|http://psi.udir.no/ontologi/kl06/loepstype-kryssloep]]
* **@no:** løpstype, kryssløp
* **@en:** type of educational pathway: cross-discipline / cross-area specialization
* **Defininsjon@no:**<br>Egenskap for programområde for å angi programområde som er kryssløp til dette programområdet.<br>
Kryssløp:<br>
Ordning som tillater valg av et Vg2-programområde som normalt krever et annet Vg1-programområde enn det en elev har fullført, eller valg av et Vg3-programområde/lærlingeløp som normalt krever et annet Vg2 enn det eleven har fullført.
* **Definition@en:**<br>Property for program area to specify a program area that is cross-discipline / cross-area specialization to this program area.<br>
Cross-area specialization, Cross-discipline:<br>
Arrangement allowing the selection of a Vg2 course that normally requires a different Vg1 course than a pupil has completed, or the selection of a Vg3 course or an apprenticeship that normally requires a different Vg2 than the pupil has completed.
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** [[programomraade|type_programomraade]]
* **Se også/See also:** [[loepstype|_type_loepstype]] som type / as a Class

### [[merkelapper|http://psi.udir.no/ontologi/kl06/merkelapper]]
* **@no:** merkelapper
* **@en:** tags
* **Defininsjon@no:**<br>Egenskap for flere typer elementer for å angi hvilke(n) merkelapp(er) (s.d) disse er koblet til
* **Definition@en:**<br>Property for several types of elements to specify which "merkelapp" (tags) these are connected to
* **Domain:** [[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]]
* **Range:** [[merkelapp|type_merkelapp]]

### [[merknads-type|http://psi.udir.no/ontologi/kl06/merknads-type]]
* **@no:** merknadstype
* **@en:** note type
* **Defininsjon@no:**<br>Egenskap for merknad for å angi om den enten er en Fagmerknad eller Vitnemålsmerknad
* **Definition@en:**<br>Property of "merknad" (note) to specify whether it is either a "Fagmerknad" (subject note) or "Vitnemålsmerknad" (diploma note)
* **Domain:** [[mernad|type_merknad]]
* **Range:** [[merknadstype|type_merknadstype]]

### [[naar-gis-det-undervisning-foerste-semester|http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-foerste-semester]]
* **@no:** når det gis undervisning første semester
* **@en:** the first semester the teaching is or was administered
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi første mulige semester det kan gis undervisning
* **Definition@en:**<br>Property for "fagkode" (subject code) to enter the first possible term it can be taught
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[semester|type_semester]]

### [[naar-gis-det-undervisning-siste-semester|http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-siste-semester]]
* **@no:** når gis det undervisning siste semester
* **@en:** the last semester the teaching is or was administered
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi siste mulige semester det kan gis undervisning
* **Definition@en:**<br>Property for "fagkode" (subject code) to enter the last possible term it can be taught
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[semester|type_semester]]

### [[naar-kan-man-ta-eksamen-foerste-semester|http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-foerste-semester]]
* **@no:** når kan man ta eksamen første semester
* **@en:** the first semester you can take exam
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi første mulige semester det kan tas eksamen
* **Definition@en:**<br>Property for "fagkode" (subject code) to enter the first possible term it may be exam
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[semester|type_semester]]

### [[naar-kan-man-ta-eksamen-siste-semester|http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-siste-semester]]
* **@no:** når kan man ta eksamen siste semester
* **@en:** the last semester you can take exam
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi siste mulige semester det kan tas eksamen
* **Definition@en:**<br>Property for "fagkode" (subject code) to enter the last possible term it may be exam
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[semester|type_semester]]

### [[oppgave|http://psi.udir.no/ontologi/kl06/oppgave]]
* **@no:** oppgave
* **@en:** Examination-arrangement
* **Defininsjon@no:**<br>Egenskap for fagkode for å angi om eksamen er sentralgitt, eller lokalt gitt (URIen til denne typen er også brukt som egenskap)
* **Definition@en:**<br>Property for "fagkode" (subject code) to specify whether the exam is centrally provided, or locally provided (the URI for this type is also used as a property)
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[semester|type_semester]]

### [[opplaeringsfag|http://psi.udir.no/ontologi/kl06/opplaeringsfag]]
* **@no:** Opplæringsfag
* **@en:** Teaching subject
* **Defininsjon@no:**<br>Strukturelt element for å angi hva en gruppe elever/lærlinger/praksiskandidater/deltakere på et gitt årstrinn skal undervises i
* **Definition@en:**<br>Structural element to define what a group of learners at a given grade should be taught
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[opplaeringsfag|type_opplaeringsfag]]
* **Se også|See also:** [[opplaeringsfag|type_opplaeringsfag]] som type / as a Class

### [[opplaeringsnivaa|http://psi.udir.no/ontologi/kl06/opplaeringsnivaa]]
* **@no:** opplæringsnivå
* **@en:** teaching level
* **Defininsjon@no:**<br>Egenskap for læreplan, fagtype og fag- og vitnemålsmerknader for å angi hvilke(t) opplæringsnivå den gjelder for
* **Definition@en:**<br>Property for "laereplan" (curriculum), "fagtype" (subject type) and "merknad" (notice) to specify which teaching level it applies
* **Domain:** [[merknad|type_merknad]], [[fagtype|type_fagtype]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[fagkode|type_fagkode]], [[opplaeringsfag|type_opplaeringsfag]]
* **Range:** [[opplaeringsnivaa|type_opplaeringsnivaa]]

### [[opplaeringssted|http://psi.udir.no/ontologi/kl06/opplaeringssted]]
* **@no:** Opplæringssted
* **@en:** Place of training
* **Defininsjon@no:**<br>Egenskap for programområde for å angi hvor opplæringen skjer, enten i “Skole” eller “Bedrift”
* **Definition@en:**<br>Property for programomraade (programme area) to specify where the training takes place either in "skole" (school) or "bedrift" (company/enterprice)
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** [[opplaeringssted|type_opplaeringssted]]
* **Se også/Ses also:** [[opplaeringssted|type_opplaeringssted]] som type / as a Class

### [[ordforklaringer|http://psi.udir.no/ontologi/kl06/ordforklaringer]]
* **@no:** ordforklaringer
* **@en:** glossaries
* **Defininsjon@no:**<br>Egenskap for "laereplan_lk20" for å angi hvilke ordforklaringer som er tilgjengelige i denne læreplanen
* **Definition@en:**<br>Property for "laereplan_lk20" (curriculum_lk20) to indicate which glossaries are available in this curriculum
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** [[ordforklaring_lk20|type_ordforklaring_lk20]]

### [[programfag|http://psi.udir.no/ontologi/kl06/programfag]]
* **@no:** Programfag
* **@en:** Programme subject
* **Defininsjon@no:**<br>Delmengde av læreplan for inndeling av det faglige innholdet i logiske blokker for læreplaner som har programfag i stedet for hovedområder
* **Definition@en:**<br>Part of curriculum for division of the academic content into logical blocks for curricula having Programfag (Programme-subject) in stead of Hovedomraade (Main-subject)
* **Domain:** [[kompetansemaalsett|type_kompetansemaalsett]], [[laereplan|type_laereplan]]
* **Range:** [[programfag|type_programfag]]
* **Se også/See also:** [[programfag|type_programfag]] som type / as a Class

### [[programomraade-type|http://psi.udir.no/ontologi/kl06/programomraade-type]]
* **@no:** programområdetype
* **@en:** programme area type
* **Defininsjon@no:**<br>Instans av programområdetype, enten Bedrift(Lærling), Skole(Elev) eller Særløp
* **Definition@en:**<br>Instance of "programomraadetype" (programme area type), either "Bedrift(Lærling)" (company/enterprise (Apprentice)), "Skole(Elev)" (School (Pupil)) or "Særløp" (special pathway)
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** [[programomraadetype|type_programomraadetype]]

### [[programomraader-referanse|http://psi.udir.no/ontologi/kl06/programomraader-referanse]]
* **@no:** referanse til programområder
* **@en:** programme areas reference
* **Defininsjon@no:**<br>Kobling mellom opplæringsfag og programområde
* **Definition@en:**<br>Connection between "opplaeringsfag" (teaching subject) and "programomraade" (programme area)
* **Domain:** [[opplaeringsfag|type_opplaeringsfag]]
* **Range:** [[programomraade|type_programomraade]]

### [[relaterte-aarstrinn|http://psi.udir.no/ontologi/kl06/relaterte-aarstrinn]]
* **@no:** relaterte årstrinn
* **@en:** related year levels
* **Defininsjon@no:**<br>Egenskap for merknad for å angi hvilke årstrinn merknaden er aktuell for
* **Definition@en:**<br>Property for "merknad" (note) to specify wich "aarstrinn" (year level(s)) the note is appropriate for
* **Domain:** [[merknad|type_merknad]]
* **Range:** [[aarstrinn|type_aarstrinn]]

### [[relaterte-fag|http://psi.udir.no/ontologi/kl06/relaterte-fag]]
* **@no:** relaterte fag
* **@en:** related subjects
* **Defininsjon@no:**<br>Egenskap for merknad som viser hvilke fagkoder den gjelder for
* **Definition@en:**<br>Property for "merknad" (notice) showing which "fagkode" (subject codes) it applies
* **Domain:** [[merknad|type_merknad]]
* **Range:** [[fagkode|type_fagkode]]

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
Dette er en egenskap for json-objektet vurderingsordning for fagkoder. For json-ld/RDF-SPARQL, se [vurderingsordning-eksamensform-paa-vitnemaalet-elev](#vurderingsordning-eksamensform-paa-vitnemaalet-elev) og [vurderingsordning-eksamensform-paa-vitnemaalet-privatist](#vurderingsordning-eksamensform-paa-vitnemaalet-privatist)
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
Dette er en egenskap i json-objektet "vurderingsordning" for fagkoder. For json-ld/RDF-SPARQL, se [vurderingsordning-type-eksamensordning-elev](#vurderingsordning-type-eksamensordning-elev) og [vurderingsordning-type-eksamensordning-privatist](#vurderingsordning-type-eksamensordning-privatist)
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
Dette er en egenskap for json-objektet vurderingsordning for fagkoder. For json-ld/RDF-SPARQL, se [vurderingsordning-vurderingsuttrykk-elev](#vurderingsordning-vurderingsuttrykk-elev) og [vurderingsordning-vurderingsuttrykk-privatist](#vurderingsordning-vurderingsuttrykk-privatist)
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




