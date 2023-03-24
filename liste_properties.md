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

## Et alternativ til denne oversikten - prøv SPARQL
I SPARQL-endepunktet vårt, har vi nå laget et repo i Beta-miljøet vårt med et utkast til ontologi for Grep. Her finner du blant annet oversikt over alle klasser og egenskaper, samt beskrivelse/definisjon av disse. Gå til https://sparql-beta-data.udir.no/sparql og velg repositoriet "Ontologi", etter at du har lest Greps SPARQL-wiki-artikkel [Ontologi for Grep](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Ontologi-for-Grep).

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

### Tabell med egenskaper, brukt av grep-typer
<img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> = tilgjengelig via json<br>
<img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"> = tilgjengelig via json-ld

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
        <td>[[benyttes-sammen-med|property_benyttes-sammen-med]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[beskrivelse|property_beskrivelse]]</td>
        <td>[[programfag|type_programfag]], [[hovedomraade|type_hovedomraade]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[verb_lk20|type_verb_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[bygger-paa|property_bygger-paa]]</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[bygger-paa-fag|property_bygger-paa-fag]]</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]], [[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[bygger-paa-programomraade|property_bygger-paa-programomraade]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[dokumenttype|property_dokumenttype]]</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[erstatter|property_erstatter]]</td>
        <td>[[laereplan|type_laereplan]], [[opplaeringsfag|type_opplaeringsfag]], [[fagkode|type_fagkode]], [[laereplan_lk20|type_laereplan_lk20]], [[programomraade|type_programomraade]], [[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[erstattes-av|property_erstattes-av]]</td>
        <td>[[laereplan|type_laereplan]], [[programomraade|type_programomraade]], [[opplaeringsfag|type_opplaeringsfag]], [[fagkode|type_fagkode]], [[utdanningsprogram|type_utdanningsprogram]]<br>(laereplan_lk20: mulig men ingen forekomster ennå)</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[etter-aarstrinn|property_etter-aarstrinn]]</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]]<br>[[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[etter-fag|property_etter-fag]]</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[fagets-relevans|property_fagets-relevans]]</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[fagkategori|property_fagkategori]]</td>
        <td>[[fagomraade|type_fagomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[fagkode-referanser|property_fagkode-referanser]]</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[fagomraade-referanser|property_fagomraade-referanser]]</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[fagtype|property_fagtype]]</td>
        <td>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[opplaeringsfag|type_opplaeringsfag]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[fastsatt-dato|property_fastsatt-dato]]</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[fastsatt-spraak|property_fastsatt-spraak]]</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[fastsettelsestekst|property_fastsettelsestekst]]</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[foerste-semester|property_foerste-semester]]</td>
        <td>[[programomraade|type_programomraade]], [[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[for-aarstrinn|property_for-aarstrinn]]</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[forklaring|property_forklaring]]</td>
        <td>[[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[formaal|property_formaal]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[fortsetter-opplaering-i-samme-kompetansemaalsett-som|property_fortsetter-opplaering-i-samme-kompetansemaalsett-som]]</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[gjenbruk-av|property_gjenbruk-av]]</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[globalt-verb|property_globalt-verb]]</td>
        <td>[[verb_lk20|type_verb_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[grep-type|property_grep-type]]</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[grunnleggende-ferdigheter|property_grunnleggende-ferdigheter]]</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[grunnleggende-ferdigheter-kapittel|property_grunnleggende-ferdigheter-kapittel]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-digitale, se [[grunnleggende-ferdigheter-kapittel|property_grunnleggende-ferdigheter-kapittel]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-fritekst, se [[grunnleggende-ferdigheter-kapittel|property_grunnleggende-ferdigheter-kapittel]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-innledning, se [[grunnleggende-ferdigheter-kapittel|property_grunnleggende-ferdigheter-kapittel]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-lese, se [[grunnleggende-ferdigheter-kapittel|property_grunnleggende-ferdigheter-kapittel]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-muntlig, se [[grunnleggende-ferdigheter-kapittel|property_grunnleggende-ferdigheter-kapittel]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-regne, se [[grunnleggende-ferdigheter-kapittel|property_grunnleggende-ferdigheter-kapittel]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>grunnleggende-ferdigheter-skriftlig, se [[grunnleggende-ferdigheter-kapittel|property_grunnleggende-ferdigheter-kapittel]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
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
        <td>[[gyldig-fra|property_gyldig-fra]]</td>
        <td>For json, se [[gyldighet|property_gyldighet]]<br>json-ld:<br>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]], [[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[gyldig-til|property_gyldig-til]]</td>
        <td>For json, se [[gyldighet|property_gyldighet]]<br>json-ld:<br>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[merknad|type_merknad]] (laereplan_lk20: ingen forekomster ennå)</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[hovedomraade-fritekst|property_hovedomraade-fritekst]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[hovedomraade-innledning|property_hovedomraade-innledning]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[hovedomraader|property_hovedomraader]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[hovedomraader-i-kontekst-av-kompetansemaalsett|property_hovedomraader-i-kontekst-av-kompetansemaalsett]]</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[id|property_id]]</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[iso-639-2-kode|property_iso-639-2-kode]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[kan-knyttes-til-fag|property_kan-knyttes-til-fag]]</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[kan-knyttes-til-laereplan|property_kan-knyttes-til-laereplan]]</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[kan-knyttes-til-programomraade|property_kan-knyttes-til-programomraade]]</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[kjerneelementer|property_kjerneelementer]]</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[kode|property_kode]]</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[kompetansemaal|property_kompetansemaal]]</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[kompetansemaal-innledning|property_kompetansemaal-innledning]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[kompetansemaalsett|property_kompetansemaalsett]]</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[kortform|property_kortform]]</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[aarstrinn|type_aarstrinn]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[karakter|type_karakter]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[krav-om-vedlegg|property_krav-om-vedlegg]]</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[laereplan-referanse|property_laereplan-referanse]]</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[landsdekkende-linje|property_landsdekkende-linje]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[landslinje|property_landslinje]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[loepstype-kryssloep|property_loepstype-kryssloep]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[merkelapper|property_merkelapper]]</td>
        <td>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[merknad-bruksomraade|property_merknad-bruksomraade]]</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[merknads-type|property_merknads-type]]</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[naar-gis-det-undervisning-foerste-semester|property_naar-gis-det-undervisning-foerste-semester]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[naar-gis-det-undervisning-siste-semester|property_naar-gis-det-undervisning-siste-semester]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[naar-kan-man-ta-eksamen-foerste-semester|property_naar-kan-man-ta-eksamen-foerste-semester]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[naar-kan-man-ta-eksamen-siste-semester|property_naar-kan-man-ta-eksamen-siste-semester]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[numerisk-verdi|property_numerisk-verdi]]</td>
        <td>[[aarstrinn|type_aarstrinn]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td><a name="om-faget-kapittel"></a><>[[om-faget-kapittel|property_om-faget-kapittel]]</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td><a name="omfang-til-naa"></a><del>[[omfang-til-naa|property_omfang-til-naa]]</del> (utgår/obsoleting)</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[omfang-totalt|property_omfang-totalt]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[omfang-vitnemaal|property_omfang-vitnemaal]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[oppgave|property_oppgave]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[opplaeringsfag|property_opplaeringsfag]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[opplaeringsnivaa|property_opplaeringsnivaa]]</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[laereplan|type_laereplan]], [[opplaeringsfag|type_opplaeringsfag]], [[laereplan_lk20|type_laereplan_lk20]], [[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[opplaeringssted|property_opplaeringssted]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[opplaeringstid|property_opplaeringstid]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[ordforklaringer|property_ordforklaringer]]</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[programfag|property_programfag]]</td>
        <td>[[laereplan|type_laereplan]], [[kompetansemaalsett|type_kompetansemaalsett]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[programomraade-type|property_programomraade-type]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[programomraader-referanse|property_programomraader-referanse]]</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[rekkefoelge|property_rekkefoelge]]</td>
        <td>[[fagtype,|type_fagtype]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[spraak|type_spraak]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[relaterte-aarstrinn|property_relaterte-aarstrinn]]</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[relaterte-fag|property_relaterte-fag]]</td>
        <td>[[merknad|type_merknad]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[sensur|property_sensur]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[sist-endret|property_sist-endret]]</td>
        <td>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]], [[tidligere-navn|type_tidligere-navn]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[siste-eksamen|property_siste-eksamen]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[siste-semester|property_siste-semester]]</td>
        <td>[[programomraade|type_programomraade]], [[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[sluttkompetanse|property_sluttkompetanse]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[soekehjelp-navn-motsatt-maalform|property_soekehjelp-navn-motsatt-maalform]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[standpunktvurdering|property_standpunktvurdering]]</td>
        <td>[[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[status|property_status]]</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[struktur|property_struktur]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilgjengelige-spraak|property_tilgjengelige-spraak]]</td>
        <td>[[laereplan|type_laereplan]], [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilhoerende-kompetansemaalsett|property_tilhoerende-kompetansemaalsett]]</td>
        <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilhoerer-kompetansemaalsett|property_tilhoerer-kompetansemaalsett]]</td>
        <td>[[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilhoerer-laereplan|property_tilhoerer-laereplan|]]</td>
        <td>[[kompetansemaalsett|type_kompetansemaalsett]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[kompetansemaal|type_kompetansemaal]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilknyttede-fag|property_tilknyttede-fag]]</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilknyttede-grunnleggende-ferdigheter|property_tilknyttede-grunnleggende-ferdigheter]]</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilknyttede-kjerneelementer|property_tilknyttede-kjerneelementer]]</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilknyttede-laereplaner|property_tilknyttede-laereplaner]]</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilknyttede-programomraader|property_tilknyttede-programomraader]]</td>
        <td>[[merkelapp|type_merkelapp]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilknyttede-tverrfaglige-temaer|property_tilknyttede-tverrfaglige-temaer]]</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilknyttede-verb|property_tilknyttede-verb]]</td>
        <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tilleggsopplysninger|property_tilleggsopplysninger]]</td>
        <td>[[fagkode|type_fagkode]], [[laereplan|type_laereplan]], [[programomraade|type_programomraade]], [[opplaeringsfag|type_opplaeringsfag]], [[laereplan_lk20|type_laereplan_lk20]], [[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[timetall|property_timetall]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tittel|property_tittel]]</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[tverrfaglige-temaer|property_tverrfaglige-temaer]]</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[type-utdanningsprogram|property_type-utdanningsprogram]]</td>
        <td>[[utdanningsprogram|type_utdanningsprogram]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[underliggende-hovedomraader|property_underliggende-hovedomraader]]</td>
        <td>[[programfag|type_programfag]], [[hovedomraade|type_hovedomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[underveisvurdering|property_underveisvurdering]]</td>
        <td>[[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[uri|property_uri]]</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[url-data|property_url-data]]</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[utdanningsprogram-referanse|property_utdanningsprogram-referanse]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[verdier-og-prinsipper|property_verdier-og-prinsipper]]</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[verdiskapingstid|property_verdiskapingstid]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurdering|property_vurdering]]</td>
        <td>[[laereplan|type_laereplan]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning|property_vurderingsordning]]</td>
        <td>json: [[laereplan_lk20|type_laereplan_lk20]], [[fagkode|type_fagkode]]<br>json-ld: [[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"><br>Se egen artikkel [[om hvordan vurderingsordning (for fagkode) er løst i REST og RDF|om vurderingsordning i REST og RDF]]</td>
    </tr>
    <tr>
        <td>[[elevtype|property_elevtype]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[eksamensform-paa-vitnemaalet|property_eksamensform-paa-vitnemaalet]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-eksamensform-paa-vitnemaalet-elev|property_vurderingsordning-eksamensform-paa-vitnemaalet-elev]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-eksamensform-paa-vitnemaalet-privatist|property_vurderingsordning-eksamensform-paa-vitnemaalet-privatist]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO|property_halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>    
    <tr>
        <td>[[vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev|property_vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist|property_vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[hoeyeste-nivaa|property_hoeyeste-nivaa]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>    
    <tr>
        <td>[[vurderingsordning-hoeyeste-nivaa-elev|property_vurderingsordning-hoeyeste-nivaa-elev]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-hoeyeste-nivaa-privatist|property_vurderingsordning-hoeyeste-nivaa-privatist]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[standpunktvurdering|property_standpunktvurdering]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-standpunktvurdering-elev|property_vurderingsordning-standpunktvurdering-elev]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-standpunktvurdering-privatist|property_vurderingsordning-standpunktvurdering-privatist]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[trekkordning|property_trekkordning]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-trekkordning-elev|property_vurderingsordning-trekkordning-elev]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-trekkordning-privatist|property_vurderingsordning-trekkordning-privatist]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[type-eksamensordning|property_type-eksamensordning]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-type-eksamensordning-elev|property_vurderingsordning-type-eksamensordning-elev]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-type-eksamensordning-privatist|property_vurderingsordning-type-eksamensordning-privatist]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsuttrykk|property_vurderingsuttrykk]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-vurderingsuttrykk-elev|property_vurderingsordning-vurderingsuttrykk-elev]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordning-vurderingsuttrykk-privatist|property_vurderingsordning-vurderingsuttrykk-privatist]]</td>
        <td>[[fagkode|type_fagkode]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[vurderingsordninger-kapittel|property_vurderingsordninger-kapittel]]</td>
        <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"><br>Json-ld: Todo: skriv om [[bNode]] for underliggende tekst-objekter)</td>
    </tr>
    <tr>
        <td>[[yrkestittel|property_yrkestittel]]</td>
        <td>[[programomraade|type_programomraade]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-logo-24.png" alt="json" width="24" height="24"> <img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
    <tr>
        <td>[[http://www.w3.org/1999/02/22-rdf-syntax-ns#type|property_rdf-type]]</td>
        <td>[[fagkode|type_fagkode]], [[fagtype,|type_fagtype]], [[merkelapp|type_merkelapp]], [[opplaeringsnivaa|type_opplaeringsnivaa]], [[aarstrinn|type_aarstrinn]], [[laereplan|type_laereplan]], [[spraak|type_spraak]], [[kompetansemaalsett|type_kompetansemaalsett]], [[programfag|type_programfag]], [[opplaeringsfag|type_opplaeringsfag]], [[programomraade|type_programomraade]], [[hovedomraade|type_hovedomraade]], [[laereplan_lk20|type_laereplan_lk20]], [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]], [[kjerneelement_lk20|type_kjerneelement_lk20]], [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]], [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]], [[fagomraade|type_fagomraade]], [[utdanningsprogram|type_utdanningsprogram]], [[merknad|type_merknad]], [[fagkategori|type_fagkategori]], [[kompetansemaal|type_kompetansemaal]], [[karakter|type_karakter]], [[kompetansemaal_lk20|type_kompetansemaal_lk20]], [[verb_lk20|type_verb_lk20]], [[status|type_status]], [[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
        <td><img src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/json-ld-logo-24.png" alt="json-ld" width="24" height="24"></td>
    </tr>
</table>
(antall <u style="text-decoration:underline dotted"><span title="27.02.2022">p.t</span></u>: 146)