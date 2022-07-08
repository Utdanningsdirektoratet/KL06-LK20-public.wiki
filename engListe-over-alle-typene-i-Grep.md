> Sea also [[list of properties for all Grep-types|liste_properties]] (page under construction – currently only in Norwegian)
# List of all types / classes in Grep
Below we have listed all the types (classes) in Grep's data model (see the table below). When you look up an instance of a type, for example https://data.udir.no/kl06v201906/laereplaner-lk20/NOR01-06, you will see that it has a property called "grep-type" with the value "http://psi.udir.no/ontologi/kl06/laereplan_lk20" (note that this value is an URI (identifier) and not an URL (locator) yet. We have a task on our TODO list for these URIs to be able to resolve.

In the left column of the table below, you will find a list of REST documentation of all grep types. These documents are organized so that we have described all the attributes in a table with attribute description, including information about multiplicity. Where the REST objects have sub-objects, we have described these in separate tables under the main table, but for what we have called special data types, common classes and rules, we link to a [[separate page for this|Spesielle datatyper fellesklasser og regler]]. We think this simplifies the reading of these documents, but if you have suggestions for an even better way to organize this documentation, we are grateful if you [[contact us|eng_Ta kontakt med oss]].

## Array of instances of the different Grep types:
In the middle column of the table below, we have also linked up all the types with a link to a list of occurrences of the relevant type. The URLs are by shape `https://data.udir.no/kl06/v201906/[plural of the name of the grep-type]`. A given instance of a type will then have the URL by shape `https://data.udir.no/kl06/v201906/[plural of the name of the grep-type]/[the code of the instance]`, e.g.: https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06.

One thing that may be worth noting is that the array of a type shows only some of the properties of each type - not all. In essence, the identifying properties are displayed first
- id
- kode (code)
- uri
- url-data

and further language versioned title, and finally a bunch of other vital information that may be worth sorting on in searches, such as 
- grep-type
- status
- sist-endret (last modified<sup>@eng</sup>)
- gyldig-fra (valid from<sup>@eng</sup>) and
- gyldig-til (valid until (date)<sup>@eng</sup>)

To get all the data of an instance, you must follow / look up / traverse the URL of the value of the 'url-data' property if you use the standard REST API. For those who use [RDF/SPARQL](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHome), use 'uri' for the same purpose.

## Table of all grep types:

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
    <th>URL to list of occurrences of type (json-array)<br>Lables: "type" in plural</th>
    <th>Glossary lookup<sup>@nob only</sup></th>
</tr>
<tr><td>[[fagkategori|eng_type_fagkategori]]<sup>@eng</sup> | subject-category</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagkategorier">fagkategorier</a>
    </td>
    <td>
    [[fagkategori]]
    </td>
</tr>
<tr>
    <td>[[fagkode|eng_type_fagkode]]<sup>@eng</sup> | subject-code</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagkoder">fagkoder</a></td>
    <td>
    [[fagkode]] 
    </td>
</tr>
<tr>
    <td>[[fagomraade|type_fagomraade]]<sup>@nob</sup> | subject-area</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagomraader">fagomraader</a></td>
    <td>
    [[fagomraade]]
    </td>
</tr>
<tr>
    <td>[[fagtype|type_fagtype]]<sup>@nob</sup> | subject-type</td>
    <td><a href="https://data.udir.no/kl06/v201906/fagtyper">fagtyper<a></td>
    <td>
    [[fagtype]]
    </td>
</tr>
<tr>
    <td>[[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]]<sup>@nob</sup> | basic_skilss_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">grunnleggende-ferdigheter-lk20</a></td>
    <td>
    [[grunnleggende ferdigheter]]
    </td>
</tr>
<tr>
    <td>[[hovedomraade|type_hovedomraade]]<sup>@nob</sup> | main-area (LK06 only)</td>
    <td><a href="https://data.udir.no/kl06/v201906/hovedomraader">hovedomraader</a> (gjelder kun LK06-læreplaner)</td>
    <td>
    [[hovedomraade]]
    </td>
</tr>
<tr>
    <td>[[karakter|type_karakter]]<sup>@nob</sup> | mark</td>
    <td><a href="https://data.udir.no/kl06/v201906/karakterer">karakterer</a></td>
    <td>
    [[karakter]]
    </td>
</tr>
<tr>
    <td>[[kjerneelement_lk20|type_kjerneelement_lk20]]<sup>@nob</sup> core-element_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/kjerneelementer-lk20">kjerneelementer-lk20</a></td>
    <td>
    [[kjerneelement]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaal|type_kompetansemaal]]<sup>@nob</sup> | competence-aim</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaal">kompetansemaal</a></td>
    <td>
    [[kompetansemål]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaal_lk20|type_kompetansemaal_lk20]]<sup>@nob</sup> | competence-aim_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaal-lk20">kompetansemaal-lk20</a></td>
    <td>
    [[kompetansemål]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaalsett|type_kompetansemaalsett]]<sup>@nob</sup> | competence-aim-set</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaalsett">kompetansemaalsett</a></td>
    <td>
    [[kompetansemålsett]]
    </td>
</tr>
<tr>
    <td>[[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]<sup>@nob</sup> | competence-aim-set_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20">kompetansemaalsett-lk20</a></td>
    <td>
    [[kompetansemålsett]]
    </td>
</tr>
<tr>
    <td>[[laereplan|type_laereplan]]<sup>@nob</sup> | curriculum</td>
    <td><a href="https://data.udir.no/kl06/v201906/laereplaner">laereplaner</a></td>
    <td>
    [[læreplan]]
    </td>
</tr>
<tr>
    <td>[[laereplan_lk20|type_laereplan_lk20]]<sup>@nob</sup> | curriculum_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/laereplaner-lk20">laereplaner-lk20</a></td>
    <td>
    [[læreplan]]
    </td>
</tr>
<tr>
    <td>[[merkelapp|type_merkelapp]]<sup>@nob</sup> | tag</td>
    <td><a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a></td>
    <td>
    [[merkelapp]]
    </td>
</tr>
<tr>
    <td>[[merknad|type_merknad]]<sup>@nob</sup> | note</td>
    <td><a href="https://data.udir.no/kl06/v201906/merknader">merknader</a></td>
    <td>
    [[merknad]]
    </td>
</tr>
<tr>
    <td>[[opplaeringsfag|type_opplaeringsfag]]<sup>@nob</sup> | teaching-subject</td>
    <td><a href="https://data.udir.no/kl06/v201906/opplaeringsfag">opplaeringsfag</a></td>
    <td>
    [[opplæringsfag]]
    </td>
</tr>
<tr>
    <td>[[opplaeringsnivaa|type_opplaeringsnivaa]]<sup>@nob</sup> | teaching-level</td>
    <td><a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">opplaeringsnivaa</a></td>
    <td>
    [[opplæringsnivå]]
    </td>
</tr>
<tr>
    <td>[[ordforklaring_lk20|type_ordforklaring_lk20]]<sup>@nob</sup> | explanation</td>
    <td><a href="https://data.udir.no/kl06/v201906/ordforklaringer-lk20">ordforklaringer-lk20</a></td>
    <td>
    [[ordforklaring]]
    </td>
</tr>
<tr>
    <td>[[programfag|type_programfag]]<sup>@nob</sup> | programme-subject</td>
    <td><a href="https://data.udir.no/kl06/v201906/programfag">programfag</a> (gjelder kun LK06-læreplaner)</td>
    <td>
    [[programfag]]
    </td>
</tr>
<tr>
    <td>[[programomraade|type_programomraade]]<sup>@nob</sup> | programme-area</td>
    <td><a href="https://data.udir.no/kl06/v201906/programomraader">programomraader</a></td>
    <td>
    [[programområder]]
    </td>
</tr>
<tr>
    <td>[[semester|type_semester]]<sup>@nob</sup> | semester</td>
    <td><a href="https://data.udir.no/kl06/v201906/semester">semester</a></td>
    <td>
    [[semester]]
    </td>
</tr>
<tr>
    <td>[[spraak|type_spraak]]<sup>@nob</sup> | language</td>
    <td><a href="https://data.udir.no/kl06/v201906/spraak">spraak</a></td>
    <td>
    [[språk]]
    </td>
</tr>
<tr>
    <td>[[status|type_status]]<sup>@nob</sup> | status</td>
    <td><a href="https://data.udir.no/kl06/v201906/status">status</a></td>
    <td>
    [[status]]
    </td>
</tr>
<tr>
    <td>[[tidligere-navn|type_tidligere-navn]]<sup>@nob</sup> | former-name</td>
    <td><a href="https://data.udir.no/kl06/v201906/tidligere-navn">tidligere-navn</a></td>
    <td>
    [[tidligere navn]]
    </td>
</tr>
<tr>
    <td>[[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]]<sup>@nob</sup> | cross_curriculum_priorities_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20">tverrfaglige-temaer-lk20</a></td>
    <td>
    [[tverrfaglige temaer]]
    </td>
</tr>
<tr>
    <td>[[utdanningsprogram|type_utdanningsprogram]]<sup>@nob</sup> | education-programme</td>
    <td><a href="https://data.udir.no/kl06/v201906/utdanningsprogram">utdanningsprogram</a></td>
    <td>
    [[utdanningsprogram]]
    </td>
</tr>
<tr>
    <td>[[verb_lk20|type_verb_lk20]]<sup>@nob</sup> | verb_lk20</td>
    <td><a href="https://data.udir.no/kl06/v201906/verb-lk20">verb-lk20</a></td>
    <td>
    [[verb]]
    </td>
</tr>
<tr>
    <td>[[aarstrinn|type_aarstrinn]]<sup>@nob</sup> | year-level</td>
    <td><a href="https://data.udir.no/kl06/v201906/aarstrinn">aarstrinn</a></td>
    <td>
    [[årstrinn]]
    </td>
</tr>

</table>