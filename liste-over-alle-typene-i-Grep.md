> For English, see [[List of all types in Grep|engListe-over-alle-typene-i-Grep]]

> Se også [[liste over egenskaper for alle grep-typer|liste_properties]]
# Liste over alle typene i Grep
Nedenfor har vi listet opp alle typene (klassene) i Greps datamodell (se tabellen nedenfor). Når du slår opp en forekomst av en type, for eksempel https://data.udir.no/kl06v201906/laereplaner-lk20/NOR01-06, vil du se at den har en egenskap som heter "grep-type" med verdien  "http://psi.udir.no/ontologi/kl06/laereplan_lk20" (legg merke til at verdien her er en URI (identifikator) og ikke en URL (locator) foreløpig. Vi har en oppgave på at disse URIene skal kunne resolve, men vi har ingen dato for når vi kan levere dette).

I vestre kolonne i tabellen neenfor finner du liste over REST-dokumentasjon av alle grep-typene. Disse dokumentene er organisert slik at vi har beskrevet alle attributtene i en tabell med attributtbeskrivelse, inkludert informasjon om multiplisitet. Der REST-objektene har underobjekter, har vi beskrevet disse i egne tabeller under hovedtabellen, men for det vi har kalt spesielle datatyper, fellesklasser og regler, lenker vi til en [[egen side for dette|Spesielle datatyper fellesklasser og regler]]. Vi tenker dette forenkler lesingen av dokumentene, men om du har forslag til en enda bedre måte å organisere denne dokumentasjonen på, er vi takknemlig om du [[tar kontakt med oss|Ta kontakt med oss]].

## Et alternativ til denne oversikten - prøv SPARQL
Greps ontologi (alle klasser og egenskaper, med definisjoner) er ikke en del av Udirs SPARQL-tjeneste. Se Greps SPARQL-wiki-artikkel [Ontologi for Grep](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Ontologi-for-Grep) for hvor du finner den og hvordan du kan bruke den. Klassene og egenskapene, med definisjoner, finnes også som Turtle-fil: [grep.ttl](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/ontologi/grep.ttl). Definisjonene av klassene følger [Termlosen](https://data.norge.no/specification/termlosen).

## Liste over forekomster av grep-typene
I den midtre kolonnen i tabellen nedenfor har vi også lenket opp alle typene med lenke til liste over forekomster av den aktuelle typen. URLene er etter formen `https://data.udir.no/kl06/v201906/[plural av navnet på grep-typen]`. En gitt forekomst av en type vil da få URL etter formen `https://data.udir.no/kl06/v201906/[plural av navnet på grep-typen]/[koden til forekomsten]`, f.eks.: https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06. Mange lister følger ikke flertallsregelen, se [[Navnekonvensjoner]].

En annen ting det kan være verdt å merke seg, er at arrayet av en type viser bare noen av egenskapene for hver type – ikke alle. I hovedsak vises først de identifiserende egenskapene
- id
- kode
- uri
- url-data

og videre språkversjonert tittel, og til slutt et knippe annen vital informasjon det kan være verdt å sortere på i søk, slik som 
- grep-type
- status
- sist-endret
- gyldig-fra (for de typene som har denne egenskapen) og
- gyldig-til (for de typene som har denne egenskapen)

For å få fram alle dataene til en forekomst, må du følge/slå opp/traversere URLen til verdien til egenskapen 'url-data' hvis du bruker det vanlige REST APIet. For de som bruker [RDF/SPARQL](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki), bruk 'uri' til det samme formålet.

## List of lists (LOL 😉)
Vi har ingen list of lists i APIet vårt, men vi har hardkodet en som du finner i kodebiblioteket her i dette github-repoet. Se fila [lol.json](https://raw.githubusercontent.com/Utdanningsdirektoratet/KL06-LK20-public/master/lol.json). Dette er altså en liste over alle lister av alle  forekomster pr. grep-type.<br> Men ta da også hensyn til det siste avsnittet under forrige overskrift – dette med å bruke 'url-data' for å parse videre hvis du vil få ut alt pr. type.
Det som kan være praktisk med denne lista, er at den viser forskjellen på URIen til 'grep-type' og liste-URLen (verdien til 'url-data' i json-dokumentet).

## Tabell over alle grep-typene:
(røde lenker = artikkelenen er ikke skrevet ennå)

<table>
<tr>
<th>Grep-type (med lenke til REST-dokumentasjon)</th>
    <th>URL til liste over forekomster av type (json-array)</th>
    <th>Ordlisteoppslag</th>
</tr>
<!-- Ny --> 
<tr><td>[[dokumenttype|type_dokumenttype]] (ny 05.05.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/dokumenttype">dokumenttype</a>
    </td>
    <td>[[dokumenttype]]</td>
<!-- Ny --> 
<tr><td>[[eksamensform|type_eksamensform]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/eksamensformer">eksamensformer</a>
    </td>
    <td>[[eksamensform]]</td>
</tr>
<!-- Ny --> 
</tr>
<tr><td>[[eksamensordning|type_eksamensordning]] (ny 05.05.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/eksamensordninger">eksamensordninger</a>
    </td>
    <td>[[eksamensordning]]</td>
</tr>
<tr><td>[[fagkategori|type_fagkategori]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagkategorier">fagkategorier</a>
    </td>
    <td></td>
</tr>
<tr>
    <td>[[fagkode|type_fagkode]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagkoder">fagkoder</a></td>
    <td>
    [[fagkode]]
    </td>
</tr>
<tr>
    <td>[[fagomraade|type_fagomraade]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagomraader">fagomraader</a></td>
    <td></td>
</tr>
<tr>
    <td>[[fagtype|type_fagtype]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagtyper">fagtyper<a></td>
    <td></td>
</tr>
<tr>
    <td>[[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">grunnleggende-ferdigheter-lk20</a></td>
    <td></td>
</tr>
<tr>
    <td>[[hovedomraade|type_hovedomraade]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/hovedomraader">hovedomraader</a> (gjelder kun LK06-læreplaner)</td>
    <td>[[hovedområde]]</td>
</tr>
<tr>
    <td>[[karakter|type_karakter]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/karakterer">karakterer</a></td>
    <td></td>
</tr>
<tr>
    <td>[[kjerneelement_lk20|type_kjerneelement_lk20]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/kjerneelementer-lk20">kjerneelementer-lk20</a></td>
    <td>
    [[kjerneelement]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaal|type_kompetansemaal]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaal">kompetansemaal</a></td>
    <td>
    [[kompetansemål]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaal-lk20">kompetansemaal-lk20</a></td>
    <td>
    [[kompetansemål]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaalsett|type_kompetansemaalsett]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaalsett">kompetansemaalsett</a></td>
    <td>
    [[kompetansemålsett]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20">kompetansemaalsett-lk20</a></td>
    <td>
    [[kompetansemålsett]]
    </td>
</tr>
<tr>
    <td>[[laereplan|type_laereplan]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/laereplaner">laereplaner</a></td>
    <td>
    [[læreplan]]
    </td>
</tr>
<tr>
    <td>[[laereplan_lk20|type_laereplan_lk20]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/laereplaner-lk20">laereplaner-lk20</a></td>
    <td>
    [[læreplan]]
    </td>
</tr>
<tr>
    <td>[[laereplanstruktur|type_laereplanstruktur]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/laereplanstruktur">laereplanstruktur</a></td>
    <td>[[laereplanstruktur]]</td>
</tr>
<tr>
    <td>[[loepstype|type_loepstype]] (ny 05.05.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/loepstype">loepstype</a></td>
    <td>[[løpstype]]</td>
</tr>
<tr>
    <td>[[merkelapp|type_merkelapp]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a></td>
    <td></td>
</tr>
<tr>
    <td>[[merknad|type_merknad]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/merknader">merknader</a></td>
    <td>[[merknad]]</td>
</tr>
<tr>
    <td>[[merknadstype|type_merknadstype]] (ny 05.05.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/merknadstype">merknadstype</a></td>
    <td>[[merknadstype]]</td>
</tr>
<tr>
    <td>[[oppgave|type_oppgave]] (ny 05.05.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/oppgave">oppgave</a></td>
    <td>[[oppgave]]</td>
</tr>
<tr>
    <td>[[opplaeringsfag|type_opplaeringsfag]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/opplaeringsfag">opplaeringsfag</a></td>
    <td>
    [[opplæringsfag]]
    </td>
</tr>
<tr>
    <td>[[opplaeringsnivaa|type_opplaeringsnivaa]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">opplaeringsnivaa</a></td>
    <td></td>
</tr>
<tr>
    <td>[[opplaeringssted|type_opplaeringssted]] (ny 05.05.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/opplaeringssted">opplaeringssted</a></td>
    <td>[[opplæringssted]]</td>
</tr>
<tr>
    <td>[[ordforklaring_lk20|type_ordforklaring_lk20]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/ordforklaringer-lk20">ordforklaringer-lk20</a></td>
    <td></td>
</tr>
<tr>
    <td>[[programfag|type_programfag]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/programfag">programfag</a> (gjelder kun LK06-læreplaner)</td>
    <td></td>
</tr>
<tr>
    <td>[[programomraade|type_programomraade]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/programomraader">programomraader</a></td>
    <td>[[programområde]]</td>
</tr>
<tr>
    <td>[[programomraadetype|type_programomraadetype]] (ny 05.05.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/programomraadetype">programomraadetype</a></td>
    <td>[[programområdetype]]</td>
</tr>
<tr>
    <td>[[semester|type_semester]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/semester">semester</a></td>
    <td></td>
</tr>
<tr>
    <td>[[sensur|type_sensur]] (ny 05.05.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/sensur">sensur</a></td>
    <td>[[sensur]]</td>
</tr>
<tr>
    <td>[[sluttkompetanse|type_sluttkompetanse]] (ny 05.05.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/sluttkompetanse">sluttkompetanse</a></td>
    <td>[[sluttkompetanse]]</td>
</tr>
<tr>
    <td>[[spraak|type_spraak]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/spraak">spraak</a></td>
    <td></td>
</tr>
<!-- Ny GraphDB 1.7.0--> 
<tr><td>[[spraaknivaa|type_spraaknivaa]] (ny 06.12.2022)</td>
    <td><a href="https://data.udir.no/kl06/v201906/spraaknivaa">spraaknivaa</a>
    </td>
    <td>[[språknivå]]</td>
</tr>
<tr>
    <td>[[status|type_status]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/status">status</a></td>
    <td></td>
</tr>
<tr>
    <td>[[tidligere_navn|type_tidligere_navn]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/tidligere-navn">tidligere-navn</a></td>
    <td></td>
</tr>
<!-- Ny GraphDB 1.8.0 --> 
<tr><td>[[trekkordning|type_trekkordning]] (ny 28.03.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/trekkordninger">trekkordninger</a>
    </td>
    <td>[[trekkordning]]</td>
</tr>
<tr>
    <td>[[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20">tverrfaglige-temaer-lk20</a></td>
    <td></td>
</tr>
<tr>
    <td>[[utdanningsprogram|type_utdanningsprogram]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/utdanningsprogram">utdanningsprogram</a></td>
    <td>[[utdanningsprogram]]</td>
</tr>
<tr>
    <td>[[utdanningsprogramtype|type_utdanningsprogramtype]] (ny 05.05.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/utdanningsprogramtype">utdanningsprogramtype</a></td>
    <td>[[utdanningsprogramtype]]</td>
</tr>
<tr>
    <td>[[verb_lk20|type_verb_lk20]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/verb-lk20">verb-lk20</a></td>
    <td></td>
</tr>
<!-- Ny GraphDB 1.8.0--> 
<tr><td>[[vurderingsuttrykk|type_vurderingsuttrykk]] (ny 28.03.2023)</td>
    <td><a href="https://data.udir.no/kl06/v201906/vurderingsuttrykk">vurderingsuttrykk</a>
    </td>
    <td>[[vurderingsuttrykk]]</td>
</tr>
<tr>
    <td>[[aarstrinn|type_aarstrinn]]</td>
    <td><a href="https://data.udir.no/kl06/v201906/aarstrinn">aarstrinn</a></td>
    <td>
    [[årstrinn]]
    </td>
</tr>

</table>