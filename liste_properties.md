> Dette er en side under oppbygging. Planen er å gi en oversikt over properties, felles for REST og RDF/SPARQL.


Denne lista bygger på en (ganske tung) sparql-spørring som returnerer tilgjengelige egenskaper som er brukt av det vi har kalt grep-typer i Greps sparql-løsning. Målet er å lage en full oversikt, slik at det er lett å se både likheter og forskjeller på hvordan typer og egenskaper for typene er uttrykt mellom løsningene våre for REST(json) og RDF/SPARQL.

Til nå har vi bare laget lista. Det som gjenstår, er å gå igjennom egenskap for egenskap og sammenligne RDF vs REST.<br>
Her er spørringen vi har tatt som utgangspunkt:
 ```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?prop (concat(group_concat(distinct ?type;separator=', ')) as ?grepType) where { 
    ?s u:grep-type ?type ;
        ?prop ?o2
    MINUS { ?s u:grep-type ?o ;
                ?prop ?o2 ;
            FILTER REGEX(str(?prop), "gyldighet", "i") # Se artikkel i SPARQL-wikien om forflatning (stikkord, "gyldighet")
    }
} 
GROUP BY ?prop 
ORDER BY ?prop
```
For veiledning med SPARQL-spørringer, se <a href="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki">SPARQL-wikien vår</a>.

# Liste over properties/egenskaper i Grep

|Properties|For grep-type(r), kommaseparert |Merknad|
|:----|:----|:----|
|aarstimer|programomraade| |
|aarstimer-doeve-og-tunghoerte|programomraade| |
|aarstimer-formgivningsfag|programomraade| |
|aarstimer-samisk|programomraade| |
|aarstrinn|programomraade| |
|benyttes-paa-aarstrinn|kompetansemaalsett| |
|benyttes-sammen-med|fagkode| |
|beskrivelse|programfag,  hovedomraade,  kjerneelement_lk20,  verb_lk20,  ordforklaring_lk20| |
|bygger-paa|kompetansemaal_lk20| |
|bygger-paa-fag|opplaeringsfag,  fagkode| |
|bygger-paa-programomraade|programomraade| |
|dokumenttype|merknad| |
|erstatter|laereplan,  opplaeringsfag,  fagkode,  laereplan_lk20,  programomraade,  utdanningsprogram| |
|erstattes-av|laereplan,  programomraade,  opplaeringsfag,  fagkode,  utdanningsprogram| |
|etter-aarstrinn|kompetansemaalsett| |
|etter-fag|kompetansemaalsett,  kompetansemaalsett_lk20| |
|fagets-relevans|laereplan_lk20| |
|fagkategori|fagomraade| |
|fagkode-referanser|opplaeringsfag| |
|fagomraade-referanser|opplaeringsfag| |
|fagtype|fagkode,  laereplan,  opplaeringsfag,  laereplan_lk20| |
|fastsatt-dato|laereplan,  laereplan_lk20| |
|fastsatt-spraak|laereplan,  laereplan_lk20| |
|fastsettelsestekst|laereplan,  laereplan_lk20| |
|foerste-semester|programomraade,  utdanningsprogram| |
|for-aarstrinn|opplaeringsfag| |
|forklaring|kjerneelement_lk20,  kompetansemaal_lk20| |
|formaal|laereplan| |
|fortsetter-opplaering-i-samme-kompetansemaalsett-som|opplaeringsfag| |
|globalt-verb|verb_lk20| |
|grep-type|fagkode,  fagtype,  merkelapp,  opplaeringsnivaa,  aarstrinn,  laereplan,  spraak,  kompetansemaalsett,  programfag,  opplaeringsfag,  programomraade,  hovedomraade,  laereplan_lk20,  grunnleggende_ferdighet_lk20,  kjerneelement_lk20,  kompetansemaalsett_lk20,  tverrfaglig_tema_lk20,  fagomraade,  utdanningsprogram,  merknad,  fagkategori,  kompetansemaal,  karakter,  kompetansemaal_lk20,  verb_lk20,  status,  ordforklaring_lk20| |
|grunnleggende-ferdigheter|laereplan_lk20| |
|grunnleggende-ferdigheter-digitale|laereplan| |
|grunnleggende-ferdigheter-fritekst|laereplan| |
|grunnleggende-ferdigheter-innledning|laereplan| |
|grunnleggende-ferdigheter-lese|laereplan| |
|grunnleggende-ferdigheter-muntlig|laereplan| |
|grunnleggende-ferdigheter-regne|laereplan| |
|grunnleggende-ferdigheter-skriftlig|laereplan| |
|gyldig-fra|fagkode,  laereplan,  laereplan_lk20,  merknad| |
|gyldig-til|laereplan,  fagkode,  merknad| |
|hovedomraade-fritekst|laereplan| |
|hovedomraade-innledning|laereplan| |
|hovedomraader|laereplan| |
|hovedomraader-i-kontekst-av-kompetansemaalsett|kompetansemaalsett| |
|id|fagkode,  fagtype,  merkelapp,  opplaeringsnivaa,  aarstrinn,  laereplan,  spraak,  kompetansemaalsett,  programfag,  opplaeringsfag,  programomraade,  hovedomraade,  laereplan_lk20,  grunnleggende_ferdighet_lk20,  kjerneelement_lk20,  kompetansemaalsett_lk20,  tverrfaglig_tema_lk20,  fagomraade,  utdanningsprogram,  merknad,  fagkategori,  kompetansemaal,  karakter,  kompetansemaal_lk20,  verb_lk20,  status,  ordforklaring_lk20| |
|iso-639-2-kode|fagkode| |
|kan-knyttes-til-fag|merkelapp| |
|kan-knyttes-til-laereplan|merkelapp| |
|kan-knyttes-til-programomraade|merkelapp| |
|kjerneelementer|laereplan_lk20| |
|kode|fagkode,  fagtype,  merkelapp,  opplaeringsnivaa,  aarstrinn,  laereplan,  spraak,  kompetansemaalsett,  programfag,  opplaeringsfag,  programomraade,  hovedomraade,  laereplan_lk20,  grunnleggende_ferdighet_lk20,  kjerneelement_lk20,  kompetansemaalsett_lk20,  tverrfaglig_tema_lk20,  fagomraade,  utdanningsprogram,  merknad,  fagkategori,  kompetansemaal,  karakter,  kompetansemaal_lk20,  verb_lk20,  status,  ordforklaring_lk20| |
|kompetansemaal|kompetansemaalsett,  kompetansemaalsett_lk20| |
|kompetansemaal-innledning|laereplan| |
|kompetansemaalsett|laereplan,  laereplan_lk20| |
|kortform|fagkode,  fagtype,  aarstrinn,  opplaeringsfag,  programomraade,  laereplan_lk20,  kompetansemaalsett_lk20,  utdanningsprogram,  merknad,  karakter| |
|krav-om-vedlegg|merknad| |
|laereplan-referanse|opplaeringsfag| |
|landsdekkende-linje|programomraade| |
|landslinje|programomraade| |
|loepstype-kryssloep|programomraade| |
|merkelapper|fagkode,  laereplan,  opplaeringsfag,  programomraade,  laereplan_lk20| |
|merknad-bruksomraade|merknad| |
|merknads-type|merknad| |
|naar-gis-det-undervisning-foerste-semester|fagkode| |
|naar-gis-det-undervisning-siste-semester|fagkode| |
|naar-kan-man-ta-eksamen-foerste-semester|fagkode| |
|naar-kan-man-ta-eksamen-siste-semester|fagkode| |
|numerisk-verdi|aarstrinn| |
|omfang-til-naa|fagkode| |
|omfang-totalt|fagkode| |
|omfang-vitnemaal|fagkode| |
|oppgave|fagkode| |
|opplaeringsfag|fagkode| |
|opplaeringsnivaa|fagkode,  fagtype,  laereplan,  opplaeringsfag,  laereplan_lk20,  merknad| |
|opplaeringssted|programomraade| |
|opplaeringstid|programomraade| |
|ordforklaringer|laereplan_lk20| |
|programfag|laereplan,  kompetansemaalsett| |
|programomraade-type|programomraade| |
|programomraader-referanse|opplaeringsfag| |
|rekkefoelge|fagtype,  opplaeringsnivaa,  aarstrinn,  spraak,  grunnleggende_ferdighet_lk20,  kjerneelement_lk20,  kompetansemaalsett_lk20,  tverrfaglig_tema_lk20,  kompetansemaal_lk20,  verb_lk20,  ordforklaring_lk20| |
|relaterte-aarstrinn|merknad| |
|relaterte-fag|merknad| |
|sensur|fagkode| |
|sist-endret|fagkode,  laereplan,  opplaeringsfag,  programomraade,  laereplan_lk20,  grunnleggende_ferdighet_lk20,  kjerneelement_lk20,  kompetansemaalsett_lk20,  tverrfaglig_tema_lk20,  fagomraade,  utdanningsprogram,  merknad,  fagkategori,  kompetansemaal,  kompetansemaal_lk20,  verb_lk20,  ordforklaring_lk20| |
|siste-eksamen|laereplan| |
|siste-semester|programomraade,  utdanningsprogram| |
|sluttkompetanse|programomraade| |
|soekehjelp-navn-motsatt-maalform|laereplan| |
|standpunktvurdering|kompetansemaalsett_lk20| |
|status|fagkode,  fagtype,  opplaeringsnivaa,  aarstrinn,  laereplan,  spraak,  opplaeringsfag,  programomraade,  laereplan_lk20,  grunnleggende_ferdighet_lk20,  kjerneelement_lk20,  kompetansemaalsett_lk20,  tverrfaglig_tema_lk20,  fagomraade,  utdanningsprogram,  merknad,  fagkategori,  kompetansemaal,  kompetansemaal_lk20,  verb_lk20,  ordforklaring_lk20| |
|struktur|laereplan| |
|tilgjengelige-spraak|laereplan,  laereplan_lk20| |
|tilhoerende-kompetansemaalsett|opplaeringsfag| |
|tilhoerer-kompetansemaalsett|kompetansemaal,  kompetansemaal_lk20| |
|tilhoerer-laereplan|kompetansemaalsett,  kjerneelement_lk20,  kompetansemaalsett_lk20,  kompetansemaal,  kompetansemaal_lk20,  verb_lk20,  ordforklaring_lk20| |
|tilknyttede-fag|merkelapp| |
|tilknyttede-grunnleggende-ferdigheter|kompetansemaal_lk20| |
|tilknyttede-kjerneelementer|kompetansemaal_lk20| |
|tilknyttede-laereplaner|merkelapp| |
|tilknyttede-programomraader|merkelapp| |
|tilknyttede-tverrfaglige-temaer|kompetansemaal_lk20| |
|tilknyttede-verb|kompetansemaal_lk20| |
|tilleggsopplysninger|fagkode,  laereplan,  programomraade,  opplaeringsfag,  laereplan_lk20,  utdanningsprogram| |
|timetall|laereplan| |
|tittel|fagkode,  fagtype,  merkelapp,  opplaeringsnivaa,  aarstrinn,  laereplan,  spraak,  kompetansemaalsett,  programfag,  opplaeringsfag,  programomraade,  hovedomraade,  laereplan_lk20,  grunnleggende_ferdighet_lk20,  kjerneelement_lk20,  kompetansemaalsett_lk20,  tverrfaglig_tema_lk20,  fagomraade,  utdanningsprogram,  merknad,  fagkategori,  kompetansemaal,  karakter,  kompetansemaal_lk20,  verb_lk20,  status,  ordforklaring_lk20| |
|tverrfaglige-temaer|laereplan_lk20| |
|type-utdanningsprogram|utdanningsprogram| |
|underliggende-hovedomraader|programfag,  hovedomraade| |
|underveisvurdering|kompetansemaalsett_lk20| |
|uri|fagkode,  fagtype,  merkelapp,  opplaeringsnivaa,  aarstrinn,  laereplan,  spraak,  kompetansemaalsett,  programfag,  opplaeringsfag,  programomraade,  hovedomraade,  laereplan_lk20,  grunnleggende_ferdighet_lk20,  kjerneelement_lk20,  kompetansemaalsett_lk20,  tverrfaglig_tema_lk20,  fagomraade,  utdanningsprogram,  merknad,  fagkategori,  kompetansemaal,  karakter,  kompetansemaal_lk20,  verb_lk20,  status,  ordforklaring_lk20| |
|url-data|fagkode,  fagtype,  merkelapp,  opplaeringsnivaa,  aarstrinn,  laereplan,  spraak,  kompetansemaalsett,  programfag,  opplaeringsfag,  programomraade,  hovedomraade,  laereplan_lk20,  grunnleggende_ferdighet_lk20,  kjerneelement_lk20,  kompetansemaalsett_lk20,  tverrfaglig_tema_lk20,  fagomraade,  utdanningsprogram,  merknad,  fagkategori,  kompetansemaal,  karakter,  kompetansemaal_lk20,  verb_lk20,  status,  ordforklaring_lk20| |
|utdanningsprogram-referanse|programomraade| |
|verdier-og-prinsipper|laereplan_lk20| |
|verdiskapingstid|programomraade| |
|vurdering|laereplan|TODO: skrive om vurdering-kapittel = objekt med overskrift og tekst osv... (Str)|
|vurderingsordning|laereplan_lk20| |
|vurderingsordning-eksamensform-paa-vitnemaalet-elev|fagkode| |
|vurderingsordning-eksamensform-paa-vitnemaalet-privatist|fagkode| |
|vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev|fagkode| |
|vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist|fagkode| |
|vurderingsordning-hoeyeste-nivaa-elev|fagkode| |
|vurderingsordning-hoeyeste-nivaa-privatist|fagkode| |
|vurderingsordning-standpunktvurdering-elev|fagkode| |
|vurderingsordning-standpunktvurdering-privatist|fagkode| |
|vurderingsordning-trekkordning-elev|fagkode| |
|vurderingsordning-trekkordning-privatist|fagkode| |
|vurderingsordning-type-eksamensordning-elev|fagkode| |
|vurderingsordning-type-eksamensordning-privatist|fagkode| |
|vurderingsordning-vurderingsuttrykk-elev|fagkode| |
|vurderingsordning-vurderingsuttrykk-privatist|fagkode| |
|vurderingsordninger-kapittel|laereplan_lk20| |
|yrkestittel|programomraade| |
|http://www.w3.org/1999/02/22-rdf-syntax-ns#type|fagkode,  fagtype,  merkelapp,  opplaeringsnivaa,  aarstrinn,  laereplan,  spraak,  kompetansemaalsett,  programfag,  opplaeringsfag,  programomraade,  hovedomraade,  laereplan_lk20,  grunnleggende_ferdighet_lk20,  kjerneelement_lk20,  kompetansemaalsett_lk20,  tverrfaglig_tema_lk20,  fagomraade,  utdanningsprogram,  merknad,  fagkategori,  kompetansemaal,  karakter,  kompetansemaal_lk20,  verb_lk20,  status,  ordforklaring_lk20| |
