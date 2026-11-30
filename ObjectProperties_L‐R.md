> [Tilbake til oversikten](liste_properties)

### [[laereplan-referanse|http://psi.udir.no/ontologi/kl06/laereplan-referanse]]
* **@no:** læreplan-referanse
* **@en:** curriculum reference
* **Defininsjon@no:**<br>kobling fra et opplæringsfag til en læreplan
* **Definition@en:**<br>link from a teaching subject to a curriculum
* **Merknad@no:**<br>Verdien er en liste (array).
* **Domain:** [[opplaeringsfag|type_opplaeringsfag]]
* **Range:** [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]



### [[laereplanstruktur|http://psi.udir.no/ontologi/kl06/laereplanstruktur]]
* **@no:** læreplanstruktur
* **@en:** curriculum-structure
* **Defininsjon@no:**<br>læreplanstruktur en læreplan (LK20) følger
* **Definition@en:**<br>curriculum structure that a curriculum (LK20) follows
* **Merknad@no:**<br>Enten «vanlig» (strukturert etter årstrinn eller fag) eller «modulstrukturert» (strukturert etter moduler).
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** [[laereplanstruktur|type_laereplanstruktur]]



### [[loepstype-kryssloep|http://psi.udir.no/ontologi/kl06/loepstype-kryssloep]]
* **@no:** løpstype, kryssløp
* **@en:** type of educational pathway: cross-discipline / cross-area specialization
* **Defininsjon@no:**<br>programområde som er kryssløp til et annet programområde
Kryssløp:<br>
Ordning som tillater valg av et Vg2-programområde som normalt krever et annet Vg1-programområde enn det en elev har fullført, eller valg av et Vg3-programområde/lærlingeløp som normalt krever et annet Vg2 enn det eleven har fullført.
* **Definition@en:**<br>programme area that is a cross-discipline pathway (kryssløp) to another programme area
* **Merknad@no:**<br>Kryssløp er en ordning som tillater valg av et Vg2-programområde som normalt krever et annet Vg1-programområde enn det en elev har fullført, eller valg av et Vg3-programområde eller lærlingeløp som normalt krever et annet Vg2-programområde enn det eleven har fullført.
Cross-area specialization, Cross-discipline:<br>
Arrangement allowing the selection of a Vg2 course that normally requires a different Vg1 course than a pupil has completed, or the selection of a Vg3 course or an apprenticeship that normally requires a different Vg2 than the pupil has completed.
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** [[programomraade|type_programomraade]]
* **Se også/See also:** [[loepstype|type_loepstype]] som type / as a Class

### [[merkelapper|http://psi.udir.no/ontologi/kl06/merkelapper]]
* **@no:** merkelapper
* **@en:** tags
* **Defininsjon@no:**<br>merkelapper et element er koblet til
* **Definition@en:**<br>tags that an element is linked to
* **Merknad@no:**<br>Brukes av flere typer elementer.
* **Domain:** [[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]]
* **Range:** [[merkelapp|type_merkelapp]]

### [[merknads-type|http://psi.udir.no/ontologi/kl06/merknads-type]]
* **@no:** merknadstype
* **@en:** note type
* **Defininsjon@no:**<br>merknadstype en merknad har: fagmerknad eller vitnemålsmerknad
* **Definition@en:**<br>note type that a note has: subject note or diploma note
* **Domain:** [[mernad|type_merknad]]
* **Range:** [[merknadstype|type_merknadstype]]

### [[naar-gis-det-undervisning-foerste-semester|http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-foerste-semester]]
* **@no:** når det gis undervisning første semester
* **@en:** the first semester the teaching is or was administered
* **Defininsjon@no:**<br>første mulige semester en fagkode kan undervises i
* **Definition@en:**<br>first possible semester in which a subject code can be taught
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[semester|type_semester]]

### [[naar-gis-det-undervisning-siste-semester|http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-siste-semester]]
* **@no:** når gis det undervisning siste semester
* **@en:** the last semester the teaching is or was administered
* **Defininsjon@no:**<br>siste mulige semester en fagkode kan undervises i
* **Definition@en:**<br>last possible semester in which a subject code can be taught
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[semester|type_semester]]

### [[naar-kan-man-ta-eksamen-foerste-semester|http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-foerste-semester]]
* **@no:** når kan man ta eksamen første semester
* **@en:** the first semester you can take exam
* **Defininsjon@no:**<br>første mulige semester det kan tas eksamen i en fagkode
* **Definition@en:**<br>first possible semester in which an examination can be taken in a subject code
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[semester|type_semester]]

### [[naar-kan-man-ta-eksamen-siste-semester|http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-siste-semester]]
* **@no:** når kan man ta eksamen siste semester
* **@en:** the last semester you can take exam
* **Defininsjon@no:**<br>siste mulige semester det kan tas eksamen i en fagkode
* **Definition@en:**<br>last possible semester in which an examination can be taken in a subject code
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[semester|type_semester]]

### [[oppgave|http://psi.udir.no/ontologi/kl06/oppgave]]
* **@no:** oppgave
* **@en:** Examination-arrangement
* **Defininsjon@no:**<br>angivelse av om eksamensoppgaven i en fagkode utarbeides sentralt eller lokalt
* **Definition@en:**<br>indication of whether the examination task in a subject code is prepared centrally or locally
* **Merknad@no:**<br>Adressen (URIen) til typen brukes også som egenskap.
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[semester|type_semester]]

### [[opplaeringsfag|http://psi.udir.no/ontologi/kl06/opplaeringsfag]]
* **@no:** Opplæringsfag
* **@en:** Teaching subject
* **Defininsjon@no:**<br>opplæringsfag en fagkode hører til
* **Definition@en:**<br>teaching subject that a subject code belongs to
* **Merknad@no:**<br>Fungerer som bro mellom fagkode og læreplan.
* **Domain:** [[fagkode|type_fagkode]]
* **Range:** [[opplaeringsfag|type_opplaeringsfag]]
* **Se også|See also:** [[opplaeringsfag|type_opplaeringsfag]] som type / as a Class

### [[opplaeringsnivaa|http://psi.udir.no/ontologi/kl06/opplaeringsnivaa]]
* **@no:** opplæringsnivå
* **@en:** teaching level
* **Defininsjon@no:**<br>opplæringsnivå en læreplan, en fagtype eller en merknad gjelder for
* **Definition@en:**<br>teaching level that a curriculum, a subject type or a note applies to
* **Domain:** [[merknad|type_merknad]], [[fagtype|type_fagtype]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[fagkode|type_fagkode]], [[opplaeringsfag|type_opplaeringsfag]]
* **Range:** [[opplaeringsnivaa|type_opplaeringsnivaa]]

### [[opplaeringssted|http://psi.udir.no/ontologi/kl06/opplaeringssted]]
* **@no:** Opplæringssted
* **@en:** Place of training
* **Defininsjon@no:**<br>sted der opplæringen i et programområde skjer: skole eller bedrift
* **Definition@en:**<br>place where the training in a programme area takes place: school or company
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** [[opplaeringssted|type_opplaeringssted]]
* **Se også/Ses also:** [[opplaeringssted|type_opplaeringssted]] som type / as a Class

### [[opprinnelige-planer|http://psi.udir.no/ontologi/kl06/opprinnelige-planer]]
* **@no:** opprinnelige planer
* **@en:** original curricula
* **Defininsjon@no:**<br>ordinære læreplaner en modulstrukturert læreplan (LK20) er laget fra
* **Definition@en:**<br>ordinary curricula that a module-structured curriculum (LK20) is made from
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** [[laereplan_lk20|type_laereplan_lk20]]

### [[ordforklaringer|http://psi.udir.no/ontologi/kl06/ordforklaringer]]
* **@no:** ordforklaringer
* **@en:** glossaries
* **Defininsjon@no:**<br>ordforklaringer som er tilgjengelige i en LK20-læreplan
* **Definition@en:**<br>word explanations that are available in an LK20 curriculum
* **Domain:** [[laereplan_lk20|type_laereplan_lk20]]
* **Range:** [[ordforklaring_lk20|type_ordforklaring_lk20]]

### [[programfag|http://psi.udir.no/ontologi/kl06/programfag]]
* **@no:** Programfag
* **@en:** Programme subject
* **Defininsjon@no:**<br>programfag et kompetansemålsett eller en læreplan (LK06) omfatter
* **Definition@en:**<br>programme subjects that a set of competence aims or a curriculum (LK06) covers
* **Merknad@no:**<br>Brukes både på kompetansemålsett (LK06) og på læreplaner (LK06). Læreplaner med programfag har ikke hovedområder.
* **Domain:** [[kompetansemaalsett|type_kompetansemaalsett]], [[laereplan|type_laereplan]]
* **Range:** [[programfag|type_programfag]]
* **Se også/See also:** [[programfag|type_programfag]] som type / as a Class

### [[programomraade-type|http://psi.udir.no/ontologi/kl06/programomraade-type]]
* **@no:** programområdetype
* **@en:** programme area type
* **Defininsjon@no:**<br>programområdetype et programområde har: bedrift, skole eller særløp
* **Definition@en:**<br>programme area type that a programme area has: company, school or special pathway
* **Domain:** [[programomraade|type_programomraade]]
* **Range:** [[programomraadetype|type_programomraadetype]]

### [[programomraader-referanse|http://psi.udir.no/ontologi/kl06/programomraader-referanse]]
* **@no:** referanse til programområder
* **@en:** programme areas reference
* **Defininsjon@no:**<br>kobling fra et opplæringsfag til et programområde
* **Definition@en:**<br>link from a teaching subject to a programme area
* **Domain:** [[opplaeringsfag|type_opplaeringsfag]]
* **Range:** [[programomraade|type_programomraade]]

### [[relaterte-aarstrinn|http://psi.udir.no/ontologi/kl06/relaterte-aarstrinn]]
* **@no:** relaterte årstrinn
* **@en:** related year levels
* **Defininsjon@no:**<br>årstrinn en merknad er aktuell for
* **Definition@en:**<br>year level that a note is relevant for
* **Domain:** [[merknad|type_merknad]]
* **Range:** [[aarstrinn|type_aarstrinn]]

### [[relaterte-fag|http://psi.udir.no/ontologi/kl06/relaterte-fag]]
* **@no:** relaterte fag
* **@en:** related subjects
* **Defininsjon@no:**<br>fagkoder en merknad gjelder for
* **Definition@en:**<br>subject codes that a note applies to
* **Domain:** [[merknad|type_merknad]]
* **Range:** [[fagkode|type_fagkode]]

