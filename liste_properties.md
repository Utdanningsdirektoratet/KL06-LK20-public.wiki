> Denne siden er under oppbygging. Planen er å gi en oversikt over properties, felles for REST og RDF/SPARQL. Dokumentet kan inneholde mangler, og små redaksjonelle merknader (som "Todo:..." o.l.)
>
> Se også [[liste over alle typene i Grep|liste-over-alle-typene-i-Grep]]

# Liste over properties/egenskaper i Grep
Denne lista bygger på <a href="https://sparql-beta-data.udir.no/sparql?name=&infer=true&sameAs=true&query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fprop%20(concat(group_concat(distinct%20%3Ftype%3Bseparator%3D'%2C%20'))%20as%20%3FgrepType)%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Agrep-type%20%3Ftype%20%3B%0A%20%20%20%20%20%20%20%20%3Fprop%20%3Fo2%0A%20%20%20%20MINUS%20%7B%20%3Fs%20u%3Agrep-type%20%3Ftype%20%3B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3Fprop%20%3Fo2%20%3B%0A%20%20%20%20%20%20%20%20%20%20%20%20FILTER%20REGEX(str(%3Fprop)%2C%20%22gyldighet%22%2C%20%22i%22)%20%23%20Se%20artikkel%20i%20SPARQL-wikien%20om%20forflatning%20(stikkord%2C%20%22gyldighet%22)%0A%20%20%20%20%7D%0A%7D%20%0AGROUP%20BY%20%3Fprop%20%0AORDER%20BY%20%3Fprop">en ganske tung sparql-spørring (mellom 9 og 15 sek. i beta-miljøet)</a> som returnerer tilgjengelige egenskaper som er brukt av det vi har kalt <u style="text-decoration:underline dotted"><span title="grep-type blir i RDF/SPARQL-sammenheng en lokal delmengde av 
rdf:type (http://www.w3.org/1999/02/22-rdf-syntax-ns#type). 
Med andre ord – grep-typer er også rdf:type">grep-typer</span></u> i Greps sparql-løsning. 

Målet er å lage en full oversikt, slik at 
1. denne lista kan brukes som et oppslagsverk for egenskaper
2. det er lett å se både likheter og forskjeller på hvordan typer og egenskaper for typene er uttrykt mellom løsningene våre for REST(json) og RDF/SPARQL.

Til nå har vi bare laget lista. Det som gjenstår, er å gå igjennom egenskap for egenskap og lage små oppslagssider for hver egenskap, og markere om egenskapen kan brukes i REST og/eller RDF.

<!--
Her er spørringen vi har tatt som utgangspunkt:
 ```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?prop (concat(group_concat(distinct ?type;separator=', ')) as ?grepType) where { 
    ?s u:grep-type ?type ;
        ?prop ?o2
    MINUS { ?s u:grep-type ?type ;
                ?prop ?o2 ;
            FILTER REGEX(str(?prop), "gyldighet", "i") # Se artikkel i SPARQL-wikien om forflatning (stikkord, "gyldighet")
    }
} 
GROUP BY ?prop 
ORDER BY ?prop
```
For veiledning med SPARQL-spørringer, se <a href="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki">SPARQL-wikien vår</a>.
-->
<img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> = tilgjengelig via json<br>
<img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"> = tilgjengelig via json-ld

### Tabell med egenskaper, brukt av grep-typer

<table>
    <tr>
        <th style="width:33.3%">Egenskaper/properties</th>
        <th style="width:33.3%">Brukt av grep-type(r), kommaseparert</th>
        <th style="width:33.3%">merknad</th>
    </tr>
    <tr>
        <td>[[aarstimer|property_aarstimer]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[aarstimer-doeve-og-tunghoerte|property_aarstimer-doeve-og-tunghoerte]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[aarstimer-formgivningsfag|property_aarstimer-formgivningsfag]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[aarstimer-samisk|property_aarstimer-samisk]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[aarstrinn|property_aarstrinn]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[benyttes-paa-aarstrinn|property_benyttes-paa-aarstrinn]]</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]<br>issue: kompetansemaalsett_lk20 mangler i RDF</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>benyttes-sammen-med</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>beskrivelse</td>
        <td>[[programfag|type_programfag]], [[hovedomraade|type_hovedomraade]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[verb_lk20|type_verb_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>bygger-paa</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>bygger-paa-fag</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]], [[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>bygger-paa-programomraade</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>dokumenttype</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>erstatter</td>
        <td>[[laereplan|type_laereplan]], [[opplaeringsfag|type_opplaeringsfag]], [[fagkode|type_fagkode]], [[laereplan_lk20|type_laereplan_lk20]], [[programomraade|type_programomraade]], [[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>erstattes-av</td>
        <td>[[laereplan|type_laereplan]], [[programomraade|type_programomraade]], [[opplaeringsfag|type_opplaeringsfag]], [[fagkode|type_fagkode]], [[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>etter-aarstrinn</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>etter-fag</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>fagets-relevans</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>fagkategori</td>
        <td>[[fagomraade|type_fagomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>fagkode-referanser</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>fagomraade-referanser</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>fagtype</td>
        <td>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[opplaeringsfag|type_opplaeringsfag]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>fastsatt-dato</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>fastsatt-spraak</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>fastsettelsestekst</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>foerste-semester</td>
        <td>[[programomraade|type_programomraade]], [[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>for-aarstrinn</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>forklaring</td>
        <td>[[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>formaal</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>fortsetter-opplaering-i-samme-kompetansemaalsett-som</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>globalt-verb</td>
        <td>[[verb_lk20|type_verb_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grep-type</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-digitale</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-fritekst</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-innledning</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-lese</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-muntlig</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-regne</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-skriftlig</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[gyldighet|property_gyldighet]]</td>
        <td>[[fagtype|type_fagtype]], [[fagomraade|type_fagomraade]], [[hovedomraade|type_hovedomraade]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[kompetansemaalsett|type_kompetansemaalsett]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[merkelapp|type_merkelapp]], [[merknad|type_merknad]], [[opplaeringsfag|type_opplaeringsfag]], [[ordforklaring_lk20|type_ordforklaring_lk20]], [[programfag|type_programfag]], [[programomraade|type_programomraade]], [[tidligere-navn|type_tidligere-navn]], [[utdanningsprogram|type_utdanningsprogram]], [[verb_lk20|type_verb_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"><br></td>
    </tr>    
    <tr>
        <td>[[gyldighetsperiode|property_gyldighet]]</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"><br></td>
    </tr>
    <tr>
        <td>gyldig-fra</td>
        <td>For json, se [[gyldighet|property_gyldighet]]<br>json-ld:<br>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>gyldig-til</td>
        <td>For json, se [[gyldighet|property_gyldighet]]<br>json-ld:<br>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[merknad|type_merknad]] (laereplan_lk20: ingen forekomster ennå)</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>hovedomraade-fritekst</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>hovedomraade-innledning</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>hovedomraader</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>hovedomraader-i-kontekst-av-kompetansemaalsett</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>id</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>iso-639-2-kode</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>kan-knyttes-til-fag</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>kan-knyttes-til-laereplan</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>kan-knyttes-til-programomraade</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>kjerneelementer</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>kode</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>kompetansemaal</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>kompetansemaal-innledning</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>kompetansemaalsett</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>kortform</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[aarstrinn|type_aarstrinn]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[karakter|type_karakter]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>krav-om-vedlegg</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>laereplan-referanse</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>landsdekkende-linje</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>landslinje</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>loepstype-kryssloep</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>merkelapper</td>
        <td>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>merknad-bruksomraade</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>merknads-type</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>naar-gis-det-undervisning-foerste-semester</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>naar-gis-det-undervisning-siste-semester</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>naar-kan-man-ta-eksamen-foerste-semester</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>naar-kan-man-ta-eksamen-siste-semester</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>numerisk-verdi</td>
        <td>[[aarstrinn|type_aarstrinn]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>omfang-til-naa</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>omfang-totalt</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>omfang-vitnemaal</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>oppgave</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>opplaeringsfag</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>opplaeringsnivaa</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[laereplan|type_laereplan]], [[opplaeringsfag|type_opplaeringsfag]], [[laereplan_lk20|type_laereplan_lk20]], [[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>opplaeringssted</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>opplaeringstid</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>ordforklaringer</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>programfag</td>
        <td>[[laereplan|type_laereplan]], [[kompetansemaalsett|type_kompetansemaalsett]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>programomraade-type</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>programomraader-referanse</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>rekkefoelge</td>
        <td>[[fagtype,|type_fagtype]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[spraak|type_spraak]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>relaterte-aarstrinn</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>relaterte-fag</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>sensur</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>sist-endret</td>
        <td>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>siste-eksamen</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>siste-semester</td>
        <td>[[programomraade|type_programomraade]], [[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>sluttkompetanse</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>soekehjelp-navn-motsatt-maalform</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>standpunktvurdering</td>
        <td>[[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>status</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>struktur</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilgjengelige-spraak</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilhoerende-kompetansemaalsett</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilhoerer-kompetansemaalsett</td>
        <td>[[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilhoerer-laereplan</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilknyttede-fag</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilknyttede-grunnleggende-ferdigheter</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilknyttede-kjerneelementer</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilknyttede-laereplaner</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilknyttede-programomraader</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilknyttede-tverrfaglige-temaer</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilknyttede-verb</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tilleggsopplysninger</td>
        <td>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[programomraade|type_programomraade]], [[opplaeringsfag|type_opplaeringsfag]], [[laereplan_lk20|type_laereplan_lk20]], [[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>timetall</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tittel</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>tverrfaglige-temaer</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>type-utdanningsprogram</td>
        <td>[[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>underliggende-hovedomraader</td>
        <td>[[programfag|type_programfag]], [[hovedomraade|type_hovedomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>underveisvurdering</td>
        <td>[[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>uri</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>url-data</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>utdanningsprogram-referanse</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>verdier-og-prinsipper</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>verdiskapingstid</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurdering</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning</td>
        <td>json: [[laereplan_lk20|type_laereplan_lk20]], [[fagkode|type_fagkode]]<br>json-ld: [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"><br>Se egen artikkel [[om hvordan vurderingsordning (for fagkode) er løst i REST og RDF|om vurderingsordning i REST og RDF]]</td>
    </tr>
    <tr>
        <td>elevtype</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>eksamensform-paa-vitnemaalet</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-eksamensform-paa-vitnemaalet-elev</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-eksamensform-paa-vitnemaalet-privatist</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>    
    <tr>
        <td>vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>hoeyeste-nivaa</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>    
    <tr>
        <td>vurderingsordning-hoeyeste-nivaa-elev</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-hoeyeste-nivaa-privatist</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>standpunktvurdering</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-standpunktvurdering-elev</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-standpunktvurdering-privatist</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>trekkordning</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-trekkordning-elev</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-trekkordning-privatist</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>type-eksamensordning</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-type-eksamensordning-elev</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-type-eksamensordning-privatist</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsuttrykk</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-vurderingsuttrykk-elev</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordning-vurderingsuttrykk-privatist</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>vurderingsordninger-kapittel</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"><br>Json-ld: Todo: skriv om [[bNode]] for underliggende tekst-objekter)</td>
    </tr>
    <tr>
        <td>yrkestittel</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>http://www.w3.org/1999/02/22-rdf-syntax-ns#type</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
</table>
(antall <u style="text-decoration:underline dotted"><span title="27.02.2022">p.t</span></u>: 145)