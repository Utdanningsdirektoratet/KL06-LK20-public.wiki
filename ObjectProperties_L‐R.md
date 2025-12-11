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

