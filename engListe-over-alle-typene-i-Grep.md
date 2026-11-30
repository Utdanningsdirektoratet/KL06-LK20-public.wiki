> For Norwegian, see [[Liste over alle typene i Grep|liste-over-alle-typene-i-Grep]]

> See also [[list of properties for all Grep types|engliste_properties]]

# List of all types / classes in Grep
Below we have listed all the types (classes) in Grep's data model (see the table below). When you look up an instance of a type, for example https://data.udir.no/kl06v201906/laereplaner-lk20/NOR01-06, you will see that it has a property called "grep-type" with the value "http://psi.udir.no/ontologi/kl06/laereplan_lk20" (note that this value is an URI (identifier) and not an URL (locator) yet. We have a task on our TODO list for these URIs to be able to resolve).

In the left column of the table below, you will find a list of REST documentation of all grep types. There you will find attribute descriptions, including information about multiplicity. Where the REST objects have sub-objects, we have described these in separate tables under the main table, but for what we have called special data types, common classes and rules, we link to a [[separate page for this|Spesielle datatyper fellesklasser og regler]]<sup>@nob</sup>. We think this simplifies the reading of these documents, but if you have suggestions for an even better way to organize this documentation, we are grateful if you [[contact us|eng_Ta kontakt med oss]].

## An alternative to this overview: try SPARQL
Grep's ontology (all classes and properties, with definitions) is not part of Udir's SPARQL service. See the article in Grep's SPARQL wiki, [Ontologi for Grep](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Ontologi-for-Grep) (in Norwegian), for where to find it and how to use it. The classes and properties, with definitions, are also available as a Turtle file: [grep.ttl](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/ontologi/grep.ttl). The class definitions follow [Termlosen](https://data.norge.no/specification/termlosen) (the Norwegian guidelines for term work).

## Array of instances of the different Grep types:
In the middle column of the table below, we've linked up all the types with a link to a list of occurrences of the relevant type. The URLs are by shape `https://data.udir.no/kl06/v201906/[plural of the name of the grep-type]`. A given instance of a type will then have the URL by shape `https://data.udir.no/kl06/v201906/[plural of the name of the grep-type]/[the code of the instance]`, e.g.: https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06. Many lists do not follow the plural rule, see [[Naming conventions in Grep|engNavnekonvensjoner]].

Note that these array links shows only some of the properties of each type – not all. In essence, just the identifying properties displayed first:
- id
- kode (code)
- uri
- url-data

...and further language versioned title, and finally a bunch of other vital information that may be worth sorting when in "array mode", such as 
- grep-type
- status
- sist-endret (last modified<sup>@eng</sup>)
- gyldig-fra (valid from<sup>@eng</sup>) and
- gyldig-til (valid until (date)<sup>@eng</sup>)

To get all the data of an instance, you have to follow / look up / traverse the URL of the value of the 'url-data' property if you use the standard REST API. For those who use [RDF/SPARQL](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHome) (in Norwegian), use 'uri' for the same purpose.


## List of lists (LOL 😉)
We have no list of lists in our API, but we have hard-coded one that you will find in the code library in this GitHub repository. See the file [lol.json](https://raw.githubusercontent.com/Utdanningsdirektoratet/KL06-LK20-public/master/lol.json). This is a list of all lists of all instances per grep-type.<br> But also keep in mind the last paragraph under the previous heading – using 'url-data' to parse further if you want to get everything per type.
What can be practical about this list is that it shows the difference between the URI of the 'grep-type' and the list URL (the value of 'url-data' in the json document).

## Table of the Grep types / classes:

<br>

> ### Reading guide:
> Red links = article not written yet
> 
> Note that the language code marking behind a link indicates which language you can expect to find behind the link (<a href="https://example.com/">example<a><sup>@eng</sup>). 
> 
> We have also translated the property labels into English by: "example-property" <sup> @eng </sup>. You can not use these in the API, but you can use them to understand the semantic meaning of the labels. We plan to publish language-versioned SKOS schemas for Grep sometime in the future.
> 
> We will translate the documents behind the links in the first column of the table below as soon as we can, but we have to do it between other tasks and duties. It may take some time before everything is translated
<br>

<table>
<tr>
<th>Grep-type (with link to the REST documentation)</th>
    <th>JSON array of occurrences<br>(labels: "type" in plural)</th>
    <th>Glossary lookup<sup>@nob only</sup></th>
</tr>
<tr>
    <td>[[dokumenttype|eng_type_dokumenttype]] | document-type</td>
    <td><a href="https://data.udir.no/kl06/v201906/dokumenttype">dokumenttype</a></td>
    <td>
    [[dokumenttype]]
    </td>
</tr>
<tr>
    <td>[[eksamensform|eng_type_eksamensform]] | examination-form</td>
    <td><a href="https://data.udir.no/kl06/v201906/eksamensformer">eksamensformer</a></td>
    <td>
    [[eksamensform]]
    </td>
</tr>
<tr>
    <td>[[eksamensordning|eng_type_eksamensordning]] | type-of-examination-arrangement</td>
    <td><a href="https://data.udir.no/kl06/v201906/eksamensordninger">eksamensordninger</a></td>
    <td>
    [[eksamensordning]]
    </td>
</tr>
<tr><td>[[fagkategori|eng_type_fagkategori]]<sup>@eng</sup> | subject-category</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagkategorier">fagkategorier</a>
    </td>
    <td></td>
</tr>
<tr>
    <td>[[fagkode|eng_type_fagkode]]<sup>@eng</sup> | subject-code</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagkoder">fagkoder</a></td>
    <td>
    [[fagkode]] 
    </td>
</tr>
<tr>
    <td>[[fagomraade|eng_type_fagomraade]]<sup>@eng</sup> | subject-area</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagomraader">fagomraader</a></td>
    <td></td>
</tr>
<tr>
    <td>[[fagtype|eng_type_fagtype]]<sup>@eng</sup> | subject-type</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagtyper">fagtyper<a></td>
    <td></td>
</tr>
<tr>
    <td>[[grunnleggende_ferdighet_lk20|eng_type_grunnleggende_ferdighet_lk20]]<sup>@eng</sup> | basic_skills_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">grunnleggende-ferdigheter-lk20</a></td>
    <td></td>
</tr>
<tr>
    <td>[[hovedomraade|eng_type_hovedomraade]]<sup>@eng</sup> | main-area (LK06 only)</td>
    <td><a href="https://data.udir.no/kl06/v201906/hovedomraader">hovedomraader</a> (LK06 only)</td>
    <td></td>
</tr>
<tr>
    <td>[[karakter|eng_type_karakter]]<sup>@eng</sup> | grade-expression</td>
    <td><a href="https://data.udir.no/kl06/v201906/karakterer">karakterer</a></td>
    <td></td>
</tr>
<tr>
    <td>[[kjerneelement_lk20|eng_type_kjerneelement_lk20]]<sup>@eng</sup> core-element_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/kjerneelementer-lk20">kjerneelementer-lk20</a></td>
    <td>
    [[kjerneelement]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaal|eng_type_kompetansemaal]]<sup>@eng</sup> | competence-aim</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaal">kompetansemaal</a></td>
    <td>
    [[kompetansemål]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaal_lk20|eng_type_kompetansemaal_lk20]]<sup>@eng</sup> | competence-aim_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaal-lk20">kompetansemaal-lk20</a></td>
    <td>
    [[kompetansemål]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaalsett|eng_type_kompetansemaalsett]]<sup>@eng</sup> | competence-aim-set</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaalsett">kompetansemaalsett</a></td>
    <td>
    [[kompetansemålsett]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaalsett_lk20|eng_type_kompetansemaalsett_lk20]]<sup>@eng</sup> | competence-aim-set_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20">kompetansemaalsett-lk20</a></td>
    <td>
    [[kompetansemålsett]]
    </td>
</tr>
<tr>
    <td>[[laereplan|eng_type_laereplan]]<sup>@eng</sup> | curriculum</td>
    <td><a href="https://data.udir.no/kl06/v201906/laereplaner">laereplaner</a></td>
    <td>
    [[læreplan]]
    </td>
</tr>
<tr>
    <td>[[laereplan_lk20|eng_type_laereplan_lk20]]<sup>@eng</sup> | curriculum_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/laereplaner-lk20">laereplaner-lk20</a></td>
    <td>
    [[læreplan]]
    </td>
</tr>
<tr>
    <td>[[laereplanstruktur|eng_type_laereplanstruktur]] | curriculum-structure</td>
    <td><a href="https://data.udir.no/kl06/v201906/laereplanstruktur">laereplanstruktur</a></td>
    <td>
    [[laereplanstruktur]]
    </td>
</tr>
<tr>
    <td>[[loepstype|eng_type_loepstype]] | educational-pathway-type</td>
    <td><a href="https://data.udir.no/kl06/v201906/loepstype">loepstype</a></td>
    <td>
    [[løpstype]]
    </td>
</tr>
<tr>
    <td>[[merkelapp|eng_type_merkelapp]] | tag</td>
    <td><a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a></td>
    <td></td>
</tr>
<tr>
    <td>[[merknad|eng_type_merknad]] | note</td>
    <td><a href="https://data.udir.no/kl06/v201906/merknader">merknader</a></td>
    <td></td>
</tr>
<tr>
    <td>[[merknadstype|eng_type_merknadstype]] | note-type</td>
    <td><a href="https://data.udir.no/kl06/v201906/merknadstype">merknadstype</a></td>
    <td>
    [[merknadstype]]
    </td>
</tr>
<tr>
    <td>[[oppgave|eng_type_oppgave]] | examination-task</td>
    <td><a href="https://data.udir.no/kl06/v201906/oppgave">oppgave</a></td>
    <td>
    [[oppgave]]
    </td>
</tr>
<tr>
    <td>[[opplaeringsfag|eng_type_opplaeringsfag]] | teaching-subject</td>
    <td><a href="https://data.udir.no/kl06/v201906/opplaeringsfag">opplaeringsfag</a></td>
    <td>
    [[opplæringsfag]]
    </td>
</tr>
<tr>
    <td>[[opplaeringsnivaa|eng_type_opplaeringsnivaa]] | teaching-level</td>
    <td><a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">opplaeringsnivaa</a></td>
    <td></td>
</tr>
<tr>
    <td>[[opplaeringssted|eng_type_opplaeringssted]] | place-of-training</td>
    <td><a href="https://data.udir.no/kl06/v201906/opplaeringssted">opplaeringssted</a></td>
    <td>
    [[opplæringssted]]
    </td>
</tr>
<tr>
    <td>[[ordforklaring_lk20|eng_type_ordforklaring_lk20]] | word-explanation</td>
    <td><a href="https://data.udir.no/kl06/v201906/ordforklaringer-lk20">ordforklaringer-lk20</a></td>
    <td></td>
</tr>
<tr>
    <td>[[programfag|eng_type_programfag]] | programme-subject (LK06 only)</td>
    <td><a href="https://data.udir.no/kl06/v201906/programfag">programfag</a> (LK06 only)</td>
    <td></td>
</tr>
<tr>
    <td>[[programomraade|eng_type_programomraade]] | programme-area</td>
    <td><a href="https://data.udir.no/kl06/v201906/programomraader">programomraader</a></td>
    <td></td>
</tr>
<tr>
    <td>[[programomraadetype|eng_type_programomraadetype]] | programme-area-type</td>
    <td><a href="https://data.udir.no/kl06/v201906/programomraadetype">programomraadetype</a></td>
    <td>
    [[programområdetype]]
    </td>
</tr>
<tr>
    <td>[[semester|eng_type_semester]] | semester</td>
    <td><a href="https://data.udir.no/kl06/v201906/semester">semester</a></td>
    <td></td>
</tr>
<tr>
    <td>[[sensur|eng_type_sensur]] | grading-arrangement</td>
    <td><a href="https://data.udir.no/kl06/v201906/sensur">sensur</a></td>
    <td>
    [[sensur]]
    </td>
</tr>
<tr>
    <td>[[sluttkompetanse|eng_type_sluttkompetanse]] | final-competence</td>
    <td><a href="https://data.udir.no/kl06/v201906/sluttkompetanse">sluttkompetanse</a></td>
    <td>
    [[sluttkompetanse]]
    </td>
</tr>
<tr>
    <td>[[spraak|eng_type_spraak]] | language</td>
    <td><a href="https://data.udir.no/kl06/v201906/spraak">spraak</a></td>
    <td></td>
</tr>
<tr>
    <td>[[spraaknivaa|eng_type_spraaknivaa]] | language-level</td>
    <td><a href="https://data.udir.no/kl06/v201906/spraaknivaa">spraaknivaa</a></td>
    <td>
    [[språknivå]]
    </td>
</tr>
<tr>
    <td>[[status|eng_type_status]] | status</td>
    <td><a href="https://data.udir.no/kl06/v201906/status">status</a></td>
    <td></td>
</tr>
<tr>
    <td>[[tidligere-navn|eng_type_tidligere_navn]] | former-name</td>
    <td><a href="https://data.udir.no/kl06/v201906/tidligere-navn">tidligere-navn</a></td>
    <td></td>
</tr>
<tr>
    <td>[[trekkordning|eng_type_trekkordning]] | draw-system</td>
    <td><a href="https://data.udir.no/kl06/v201906/trekkordninger">trekkordninger</a></td>
    <td>
    [[trekkordning]]
    </td>
</tr>
<tr>
    <td>[[tverrfaglig_tema_lk20|eng_type_tverrfaglig_tema_lk20]] | interdisciplinary_topic_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20">tverrfaglige-temaer-lk20</a></td>
    <td></td>
</tr>
<tr>
    <td>[[utdanningsprogram|eng_type_utdanningsprogram]] | education-programme</td>
    <td><a href="https://data.udir.no/kl06/v201906/utdanningsprogram">utdanningsprogram</a></td>
    <td></td>
</tr>
<tr>
    <td>[[utdanningsprogramtype|eng_type_utdanningsprogramtype]] | education-programme-type</td>
    <td><a href="https://data.udir.no/kl06/v201906/utdanningsprogramtype">utdanningsprogramtype</a></td>
    <td>
    [[utdanningsprogramtype]]
    </td>
</tr>
<tr>
    <td>[[verb_lk20|eng_type_verb_lk20]] | verb_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/verb-lk20">verb-lk20</a></td>
    <td></td>
</tr>
<tr>
    <td>[[vurderingsuttrykk|eng_type_vurderingsuttrykk]] | expression-of-assessment</td>
    <td><a href="https://data.udir.no/kl06/v201906/vurderingsuttrykk">vurderingsuttrykk</a></td>
    <td>
    [[vurderingsuttrykk]]
    </td>
</tr>
<tr>
    <td>[[aarstrinn|eng_type_aarstrinn]] | year-level</td>
    <td><a href="https://data.udir.no/kl06/v201906/aarstrinn">aarstrinn</a></td>
    <td>
    [[årstrinn]]
    </td>
</tr>

</table>