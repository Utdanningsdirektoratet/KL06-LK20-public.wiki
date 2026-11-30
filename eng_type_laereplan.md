> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[læreplan]]


<a name="laereplan"></a>
# 1. laereplan (curriculum<sup>@eng</sup>)
###### Description
digital representation in Grep of a curriculum according to the Knowledge Promotion (LK06)

**Note:** Technical edition in Grep of the superordinate concept [[udir:Laereplan|eng_udir_Laereplan]]. See [[Superordinate concepts in the Udir namespace|engOverbegrep-under-Udir-navnerommet]] for what the superordinate concepts are.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/laereplaner">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/laereplaner/ADI2-01
```
The response (abbreviated, "…" marks omitted content): All LK06 curricula have expired, so the example has `status_utgaatt`.
```json
{
  "kode": "ADI2-01",
  "uri": "http://psi.udir.no/kl06/ADI2-01",
  "url-data": "https://data.udir.no/kl06/v201906/laereplaner/ADI2-01",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Programområde for anleggsgartner- og idrettsanleggsfag - Læreplan i felles programfag Vg2"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/laereplan",
  "status": "https://data.udir.no/kl06/v201906/status/status_utgaatt",
  "programfag-kapittel": {
    "overskrift": [
      {
        "spraak": "default",
        "verdi": "Beskrivelse av programfagene"
      },
      "…"
    ],
    "programfag": [
      {
        "kode": "PF54",
        "url-data": "https://data.udir.no/kl06/v201906/programfag/PF54",
        "tittel": [
          {
            "spraak": "default",
            "verdi": "Nyanlegg"
          },
          "…"
        ]
      },
      "… 2 in total"
    ]
  },
  "kompetansemaal-kapittel": {
    "overskrift": [
      {
        "spraak": "default",
        "verdi": "Kompetansemål"
      },
      "…"
    ],
    "innledning": [],
    "kompetansemaalsett": [
      {
        "kode": "KMS354",
        "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett/KMS354",
        "tittel": [
          {
            "spraak": "default",
            "verdi": "Nyanlegg"
          },
          "…"
        ]
      },
      "… 2 in total"
    ]
  },
  "fastsettelsesinformasjon": {
    "fastsatt-dato": "2006-12-15T00:00:00",
    "fastsettelsestekst": [
      {
        "spraak": "default",
        "verdi": "<p class=\"grep\">Fastsatt som forskrift av Utdanningsdirektoratet 15. desember 2006 etter delegasjon i brev 26.…"
      },
      "…"
    ],
    "fastsatt-spraak": {
      "kode": "nob",
      "url-data": "https://data.udir.no/kl06/v201906/spraak/nob",
      "tittel": "Bokmål"
    },
    "fastsatt-dato-overskrift": [
      {
        "spraak": "default",
        "verdi": "Fastsatt"
      },
      "…"
    ]
  },
  "fagtype": [
    {
      "kode": "fagtype_felles_programfag",
      "url-data": "https://data.udir.no/kl06/v201906/fagtyper/fagtype_felles_programfag",
      "tittel": "Felles programfag"
    }
  ],
  …
}
```

###### In SPARQL
The grep-type is `u:laereplan` (`http://psi.udir.no/ontologi/kl06/laereplan`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:laereplan ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, laereplan

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Title of the curriculum</td><td>1..*</td></tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>SSpecifies the type to be "laereplan"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the curriculum is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>merkelapper (tags<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[merkelapp|eng_type_merkelapp]]) that attach a semantic tag to the curriculum for marking and filtering purposes. See list of possible <a href="https://data.udir.no/kl06/v201906/merkelapper">tags</a>.</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="programfag-kapittel">programfag-kapittel (programme-subject-chapter<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Object holding the programme subject chapter for curricula that have programme subjects instead of main areas (ex.http://data.udir.no/kl06/v20906/laereplaner/BAT1-01, see also har-hovedomraade (has-main-area<sup>@eng</sup>) and har-programfag (has-programme-subject<sup>@eng</sup>))</td>
    <td>0..1</td>
</tr>
<tr>
    <td><a href="hovedomraade-kapittel">hovedomraade-kapittel (main-area-chapter<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Object holding the main area chapter for curricula that have a main area, see also "har-hovedomraade" (have-main-area<sup>@eng</sup>) and "har-programfag" (have-programme subjects<sup>@eng</sup>))</td>
    <td>0..1</td>
</tr>
<tr>
    <td><a href="kompetansemaal-kapittel">kompetansemaal-kapittel (competence-aim-chapter<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Object holding the competence aim chapter for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="fastsettelsesinformasjon">fastsettelsesinformasjon</a> (determination-information<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Object holding the section on who has determined the curriculum and whether there are special restrictions on who can use the curriculum.</td>
    <td>1</td>
</tr>
<tr>
    <td>fagtype (subject-type<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[fagtype|eng_type_fagtype]]) that indicates the type of subject to which this curriculum belongs.<br>Definition subject type:<br>"Grouping of subjects by <a href="https://sokeresultat.udir.no/?query=udir-1"><i>Circular Udir-1-[a given year]</a></i>".<br>
(see also <a href="https://data.udir.no/kl06/v201906/fagtyper">array of subject types</a>)</td>
    <td>1..*</td>
</tr>
<tr>
    <td>tilgjengelige-spraak (available-languages<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[spraak|eng_type_spraak]] (language<sup>@eng</sup>)) indicating the languages in which the curriculum is available</td>
    <td>1..*</td>
</tr>
<tr>
    <td>opplaeringsnivaa (teaching-levels<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[opplaeringsnivaa|eng_type_opplaeringsnivaa]] (teaching_level) indicating the level of education, either "Grunnskole" (Primary school<sup>@eng</sup>) or "Videregående opplæring" (Upper secondary education<sup>@eng</sup>).</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="gyldighetsperiode">gyldighetsperiode</a> (validity-period<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Object holding the section on when the curriculum is valid</td>
    <td>1</td>
</tr>
<tr>
    <td>erstatter (replacing<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[laereplan|eng_type_laereplan]] (curriculum<sup>@eng</sup>)) indicating which curricula this replaces.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstattes-av (replaced-by<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[laereplan|eng_type_laereplan]] (curriculum<sup>@eng</sup>)) indicating which curricula this is replaced by.</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="formaal-kapittel">formaal-kapittel</a> (purpose-chapter<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Object holding the purpose chapter of the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="timetall-kapittel">timetall-kapittel</a> (teaching-hours-chapter<sup>@eng</sup>))</td>
    <td>Object</td>
    <td>Object holding the teaching-hours-chapter of the curriculum</td>
    <td>0..1</td>
</tr>
<tr>
    <td><a href="struktur-kapittel">struktur-kapittel</a> (structure-chapter<sup>@eng</sup>))</td>
    <td>Object</td>
    <td>Object holding the structure chapter of the curriculum</td>
    <td>0..1</td>
</tr>
<tr>
    <td><a href="grunnleggende-ferdigheter-kapittel">grunnleggende-ferdigheter-kapittel</a> (basic-skills-chapter<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Object holding the basic skill chapter of the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="vurdering-kapittel">vurdering-kapittel</a> (assessment-chapter<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Object holding the assessment chapter of the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>siste-eksamen (last-examination<sup>@eng</sup>)</td>
    <td><a href="#tidsstempel">Timestamp</a></td>
    <td>Attribute for "laereplan" (curriculum) to enter the latest possible date that can be taken exam.</td><td>0..1</td>
</tr>
<tr>
    <td>soekehjelp-navn-motsatt-maalform (search-aid-name-in-opposite-language-variant<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Attribute for "laereplan" (curriculum) to specify the curriculum title on the opposite language variant than the one established - this to make it more accessible to search.</td>
    <td>0..1</td>
</tr>
<tr>
    <td>tilleggsopplysninger (comments-and-annotations<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Attribute for "laereplan" (curriculum<sup>@eng</sup>) to set administrative additional information.</td>
    <td>0..1</td>
</tr>
</table>

<a name="programfag-kapittel"></a>
## 1.1 programfag-kapittel (programme-subject-chapter<sup>@eng</sup>)
###### Description
Object holding the programme subject chapter for curricula that have programme subjects instead of main areas (ex.http://data.udir.no/kl06/v20906/laereplaner/BAT1-01), see also har-hovedomraade (has-main-area<sup>@eng</sup>) and har-programfag (has-programme-subject<sup>@eng</sup>))

###### Properties, programfag-kapittel
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Fixed heading to the programme subject chapter, e.g. bokmål (@nob): "Beskrivelse av programfagene" (Description of the programme subjects<sup>@eng</sup>) </td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="programfag-array">programfag</a></td>
    <td><a href="#programfag-array">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[programfag|eng_type_programfag]]) to indicate which programme subject(s) it belongs to</td>
    <td>1..*</td>
</tr>

</table>

<a name="programfag-array"></a>
### 1.2.1 programfag (programme subject)
###### Description
Reference to object(s) (of type [[programfag|eng_type_programfag]]) to indicate which programme subject(s) it belongs to.

###### Property, programfag
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the programme subject</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the programme subject</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the programme subject</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the programme subject</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned text</a></td>
    <td>Title of the programme subject</td><td>1..*</td></tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>SSpecifies the type to be "programfag"</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge (order<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Indicates where in the order when several programme subjects are listed in the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Description of the programme subject</td>
    <td>1..*</td>
</tr>
<tr>
    <td>underliggende-hovedomraader (underlying-main-area<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[hovedomraade|eng_type_hovedomraade]]) indicating which main area(s) fall under this programme subject hierarchically</td>
    <td>0..*</td>
</tr>
</table>



<a name="hovedomraade-kapittel"></a>
## 1.2 hovedomraade-kapittel (main-area-chapter<sup>@eng</sup>)
###### Description
Object holding the main area chapter for curricula that have a main area, see also 'har-hovedomraade' (has-main-area<sup>@eng</sup>) and "har-programfag" (has-programme-subject<sup>@eng</sup>).

###### Properties, hovedomraade-kapittel
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Fixed heading to the main area chapter, e.g. bokmål (@nob): "Hovedområder" (Main areas<sup>@eng</sup></td>
    <td>1..*</td>
</tr>
<tr>
    <td>innledning </td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Freetext field for "laereplan" (curriculum<sup>@eng</sup>) to hold the introduction on main areas of the curriculum.</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="programfag-array">programfag</a> (programme-subjects)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[programfag|eng_type_programfag]]) to indicate which programme subject(s) this main area belongs to</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="#hovedomraader-array">hovedomraader</a> (main areas)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[hovedomraade|eng_type_hovedomraade]]) to indicate which main area(s) belong to the curriculum</td>
    <td>1..*</td>
</tr>
</table>






<a name="hovedomraader-array"></a>
### 1.2.1 hovedomraader (main-areas<sup>@eng</sup>)
###### Description
Reference to object(s) (of type [[hovedomraade|eng_type_hovedomraade]]) to indicate which main area(s) belong to the curriculum

###### Properties, hovedomraade-kapittel

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned text</a></td>
    <td>Title of the main area</td><td>1..*</td></tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>SSpecifies the type to be "hovedomraade"</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge (order<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Indicates where in the order when several main areas are listed in the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Description of the main area</td>
    <td>1..*</td>
</tr>
<tr>
    <td>underliggende-hovedomraader (underlying-main-area<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[hovedomraade|eng_type_hovedomraade]]) indicating which main area(s) fall under this main area hierarchically</td>
    <td>0..*</td>
</tr>
</table>