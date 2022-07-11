> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[læreplan]]


<a name="laereplan"></a>
# 1. laereplan (curriculum<sup>@eng</sup>)
###### Description
Element expressing the overall competence a pupil, apprentice or training candidate should have after completing their training at a given year level / level in one or more subjects. (according to "Kunnskapsløftet LK06" (Knowledge promotion LK06<sup>@eng</sup>).

###### Properties, laereplan

<table>
<tr>
    <th>Proprty</th>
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
    <td>Lokally unique identifier for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique identifier for the curriculum</td>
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
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be"laereplan"</td>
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
    <td>Indicates when last changes were made to the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>merkelapper (tags<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[merkelapp|eng_type_merkelapp]]) swhich attaches to the curriculum a semantic peg / tag for marking and filtering purposes. See list of possible <a href="https://data.udir.no/kl06/v201906/merkelapper">tags</a>.</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="programfag-kapittel">programfag-kapittel (programme-subject-chapter<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Object holding the program subject chapter for curricula that have program subjects instead of main subject areas (ex.http://data.udir.no/kl06/v20906/laereplaner/BAT1-01, see also har-hovedomraade (has-main-subject-area<sup>@eng</sup>) and har-programfag (has-programme-subject<sup>@eng</sup>))</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="hovedomraade-kapittel">hovedomraade-kapittel (main-subject-area-chapter<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Object holding the main subject area chapter for curricula that have a main subject area, see also "har-hovedomraade" (have-main-subject-area<sup>@eng</sup>) and "har-programfag" (have-programme subjects<sup>@eng</sup>))</td>
    <td>1</td>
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
    <td>Reference(s) to object(s) (of the type [[fagtype|eng_type_fagtype]])which indicates the type of subject to which this curriculum belongs.<br>Definition subject type:<br>"Grouping of subjects by <a href="https://sokeresultat.udir.no/?query=udir-1"><i>Circular Udir-1-[a given year]</a></i>".<br>
(see also <a href="https://data.udir.no/kl06/v201906/fagtyper">array of subject types</a>)</td>
    <td>0..*</td>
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
    <td>1..*</td>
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
    <td>Reference(s) to object(s) (of the type [[laereplan|type_laereplan]] (curriculum<sup>@eng</sup>)) indicating which curricula this replaces.</td>
    <td>1..*</td>
</tr>
<tr>
    <td>erstattes-av (replaced-by<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[laereplan|type_laereplan]] (curriculum<sup>@eng</sup>)) indicating which curricula this is replaced by.</td>
    <td>1..*</td>
</tr>














<!-- 

Har kommet hit

-->





















<tr>
    <td><a href="formaal-kapittel">formaal-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på læreplanens formålskapittel</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="timetall-kapittel">timetall-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på læreplanens timetallkapittel</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="struktur-kapittel">struktur-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på læreplanens strukturkapittel</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="grunnleggende-ferdigheter-kapittel">grunnleggende-ferdigheter-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på læreplanens kapittel om grunnleggende ferdigheter</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="vurdering-kapittel">vurdering-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på læreplanens kapittel om vurdering</td>
    <td>1</td>
</tr>
<tr>
    <td>siste-eksamen</td><td><a href="#tidsstempel">Tidsstempel</a></td><td>Egenskap for læreplan for å angi siste mulige dato det kan tas eksamen.</td><td>0..1</td>
</tr>
<tr>
    <td><a href="soekehjelp-navn-motsatt-maalform">soekehjelp-navn-motsatt-maalform</a></td>
    <td>Str</td>
    <td>Egenskap for laereplan for å angi læreplanens tittel på motsatt målform enn den som er fastsatt for å gjøre den lettere tilgjengelig for søk</td>
    <td>1</td>
</tr>
    <td><a href="tilleggsopplysninger">tilleggsopplysninger</a></td>
    <td>Str</td>
    <td>Egenskap for laereplan for å angi administrativ tilleggsinformasjon</td>
    <td>1</td>
</tr>
</table>

<a name="programfag-kapittel"></a>
## 1.1 programfag-kapittel
###### Beskrivelse 
Objekt som holder på programfag-kapittelet for læreplaner som har programfag i stedet for hovedområder (eks. http://data.udir.no/kl06/v20906/laereplaner/BAT1-01, se også har-hovedomraade og har-programfag).

###### Attributter, programfag-kapittel
<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>overskrift</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Fast overskrift til programfag-kapittelet, f.eks bokmål: "Beskrivelse av programfagene"</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="programfag-array">programfag</a></td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt(er) (av grep-typen [[programfag|type_programfag]] for å angi hvilke(t) programfag det tilhører</td>
    <td>1..*</td>
</tr>

</table>

<a name="programfag-array"></a>
### 1.2.1 programfag
###### Beskrivelse 
Objekt som holder på hovedomraade-kapittelet for læreplaner som har hovedomraade, se også har-hovedomraade og har-programfag).

###### Attributter, programfag
<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>

<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Programfagets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "programfag"</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når flere programfag listes opp i læreplanen</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Beskrivelse av programfaget</td>
    <td>1..*</td>
</tr>
<tr>
    <td>underliggende-hovedomraader</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt (av grep-typen [[hovedomraade|type_hovedomraade]]) som angir hvilke(t) hovedområde(r) som ligger under dette programfaget hierarkisk</td>
    <td>0..*</td>
</tr>
</table>



<a name="hovedomraade-kapittel"></a>
## 1.2 hovedomraade-kapittel
###### Beskrivelse 
Objekt som holder på hovedomraade-kapittelet for læreplaner som har hovedomraade, se også har-hovedomraade og har-programfag).

###### Attributter, hovedomraade-kapittel
<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>overskrift</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Fast overskrift til hovedområdekapittelet, f.eks bokmål: "Hovedområder"</td>
    <td>1..*</td>
</tr>
    <td>innledning</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Fritekstfelt for læreplan for innledningen til hovedområdekapittelet i læreplanen</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="programfag-array">programfag</a></td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt(er) (av grep-typen [[programfag|type_programfag]] for å angi hvilke(t) programfag det tilhører</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="hovedomraader-array">hovedomraader</a></td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av grep-typen [[hovedomraade|type_hovedomraade]] for å angi hvilke(t) hovedområde(t) som hører til læreplanen</td>
    <td>1..*</td>
</tr>
</table>






<a name="hovedomraader-array"></a>
### 1.2.1 hovedomraade-hovedomraader
###### Beskrivelse 
Referanse(r) til objekt(er) (av grep-typen [[hovedomraade|type_hovedomraade]] for å angi hvilke(t) hovedområde(r) som hører til læreplanen.

###### Attributter, hovedomraade-kapittel

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>

<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Hovedområdets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "hovedområdet"</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når flere hovedområder listes opp i læreplanen (hovedområdekapittelet</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Beskrivelse av hovedområdet</td>
    <td>1..*</td>
</tr>
<tr>
    <td>underliggende-hovedomraader</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt (av grep-typen [[hovedomraade|type_hovedomraade]]) som angir hvilke(t) hovedområde(r) som ligger under dette programfaget hierarkisk</td>
    <td>0..*</td>
</tr>
</table>