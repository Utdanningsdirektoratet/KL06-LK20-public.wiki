> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[kompetansemål]]


<a name="kompetansemaal_lk20"></a>
# 1. kompetansemaal_lk20 (competence_aim_lk20<sup>@eng</sup>)
###### Description
digital representation in Grep of a competence aim in a curriculum according to the Knowledge Promotion (LK20)

**Note:** Technical edition in Grep of the superordinate concept [[udir:Kompetansemaal|eng_udir_Kompetansemaal]]. See [[Superordinate concepts in the Udir namespace|engOverbegrep-under-Udir-navnerommet]] for what the superordinate concepts are.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/kompetansemaal-lk20">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM14176
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "KM14176",
  "uri": "http://psi.udir.no/kl06/KM14176",
  "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM14176",
  "tittel": {
    "tekst": [
      {
        "spraak": "default",
        "verdi": "lese lyrikk, noveller, fagtekster og annen skjønnlitteratur og sakprosa på bokmål og nynorsk, svensk og dansk og samtale om formål, form og innhold"
      },
      "…"
    ],
    "forskrift": true
  },
  "grep-type": "http://psi.udir.no/ontologi/kl06/kompetansemaal_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "tilhoerer-kompetansemaalsett": {
    "kode": "KV1109",
    "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV1109",
    "tittel": "Kompetansemål og vurdering 7. trinn"
  },
  "tilhoerer-laereplan": {
    "kode": "NOR01-08",
    "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08",
    "tittel": "Læreplan i norsk"
  },
  "tilknyttede-kjerneelementer": [
    {
      "referanse": {
        "kode": "KE1812",
        "url-data": "https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE1812",
        "tittel": "Tekst i kontekst"
      },
      "forklaring": "[…]"
    }
  ]
}
```

###### In SPARQL
The grep-type is `u:kompetansemaal_lk20` (`http://psi.udir.no/ontologi/kl06/kompetansemaal_lk20`). The competence aims in the competence aim set KV1109:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?km a u:kompetansemaal_lk20 ;
      u:tilhoerer-kompetansemaalsett <http://psi.udir.no/kl06/KV1109> ;
      u:kode ?kode ;
      u:tittel ?tittel .
  FILTER(lang(?tittel) = "default")
} ORDER BY ?kode
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, kompetansemaal

<table>
<tr>
     <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>rekkefoelge (order<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Property that indicates where in the series of other competence aims in the same competence aim set this is to be listed</td>
    <td>1</td>
</tr>
<tr>
    <td>tilknyttede-tverrfaglige-temaer (associated-interdisciplinary_topic)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[tverrfaglig_tema_lk20|eng_type_tverrfaglig_tema_lk20]]) to indicate which interdisciplinary topic(s) the competence aim can be seen in the light of. The reference objects also (possibly) include the property 'explanation' which is a pedagogical explanation of the connection. The interdisciplinary topic can have its own explanation for the element itself<br>
    <strong>NB:</strong><br>Not a part of the regulation, but a pedagogical reading aid, developed by the curriculum authors or those who manage the curriculum.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilknyttede-kjerneelementer (associated-core-elements)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[kjerneelement_lk20|eng_type_kjerneelement_lk20]]) to indicate which core element(s) the competence aim can be seen in the light of. The reference objects also include (possibly) the property 'explanation' which is a pedagogical explanation of the link. The interdisciplinary theme can have its own explanation for the element itself.<br>
    <strong>NB:</strong><br>Not a part of the regulation, but a pedagogical reading aid, developed by the curriculum authors or those who manage the curriculum.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilknyttede-verb (associated-verb<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[verb_lk20|eng_type_verb_lk20]]) to indicate which verb(s) the competence aim can be seen in the light of.<br>
    <strong>NB:</strong><br>Not a part of the regulation, but a pedagogical reading aid, developed by the curriculum authors or those who manage the curriculum.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>bygger-paa (is_based_on<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[kompetansemaal_lk20|eng_type_kompetansemaal_lk20]]) to show the progression between competence aims (in another (former) competence aim set, either in the same curriculum, or another curriculum in an earlier year level).<br>
    <strong>NB:</strong><br>Not a part of the regulation, but a pedagogical reading aid, developed by the curriculum authors or those who manage the curriculum.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>samme-som (same-as<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Currently not in use. We are awaiting a solution for its use in connection with the revision of curricula (LK20)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilhoerer-kompetansemaalsett (belongs-to-competence-aim-set<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to one object (of type [[kompetansemaalsett_lk20|eng_type_kompetansemaalsett_lk20]]) to indicate which competence aim set the competence aim belongs to</td>
    <td>1</td>
</tr>
<tr>
    <td>tilhoerer-laereplan (belongs-to-curriculum<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to an object (of type [[laereplan_lk20|eng_type_laereplan_lk20]]) to indicate which curriculum the competence aim belongs to</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Title of the competence aim</td><td>1</td></tr>
<tr>

    <td>grep-type</td>
    <td>URI</td>
    <td>SSSpecifies the type to be "kompetansemaal_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Pedagogical text for the competence aim that is not part of the regulations, but written by the curriculum authors or those who manage the curriculum</td><td>0..*</td></tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the competence aim is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>tilknyttede-grunnleggende-ferdigheter</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[grunnleggende_ferdighet_lk20|eng_type_grunnleggende_ferdighet_lk20]]) to indicate a relation from the competence aim to basic skills. The reference objects also (optionally) include the property 'forklaring', which is an explanation of the link.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>gjenbruk-av</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to one object (of type [[kompetansemaal_lk20|eng_type_kompetansemaal_lk20]]) to indicate which competence aim this is a reuse of after a curriculum revision (1:1 backwards to the previous competence aim)</td>
    <td>0..1</td>
</tr>
<tr>
    <td>hentet-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to one object (of type [[kompetansemaal_lk20|eng_type_kompetansemaal_lk20]]) to indicate which competence aim this was taken (copied) from. Used for competence aims in [[module-structured curricula|Modulstrukturerte-læreplaner]], and shown only when the competence aim is unchanged after being taken. The value is <code>null</code> for all other competence aims</td>
    <td>0..1</td>
</tr>
</table>