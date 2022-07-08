> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[fagkode]]<sup>@nob</sup>

<a name="fagkode"></a>
# 1. fagkode (subject-code<sup>@eng</sup>)
###### Description
Element that acts as an identifier for a subject or single part of a subject, for precisely to enter training, examination implementation, evaluation and documentation, such as MAT0011 "Mathematics 10. year level, orally exam".

###### Properties, fagkode

<table>
<tr><th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the subject code</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Lokally unique identifier for the subject code</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the subject category</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the subject code</td>
    <td>1</td>
</tr>
<tr><
    td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a><sup>@nob</sup></td>
    <td>Title of the subject code</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "fagkode" (subject-code<sup>@eng</sup>)</td>
    <td>1</td>
</tr>

<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the subject code is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>merkelapper (tags<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a>(tags<sup>@nob</sup>)</td><td>
Reference(s) to objects (of type [[merkelapp|type_merkelapp]]) that associate the subject code with a semantic peg / tag for marking and filtering purposes. See list of possible <a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a>.</td><td>0..*</td>
</tr>

<tr>
    <td><a href="#vurderingsordning">vurderingsordning (examination-and-assesment<sup>@eng)</a></td>
    <td>Array</td>
    <td>Array of objects (for pupil and external candidate, respectively) that collect information about the examination and assessment scheme.</td>
    <td>0..*</td>
</tr>

<tr>
    <td>opplaeringsfag (teachibg subject<sup>eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to objects (of the grep-type [[opplaeringsfag|type_opplaeringsfag]]) which indicates what a group of pupils / apprentices / private candidates should be taught (acts as a bridge between subject code and curriculum in the data model)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>benyttes-sammen-med /used-together-with<sup>@eng</sup></td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Subject code property to specify other subject codes it belongs to (in the same training subject)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>erstatter (replaces<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Indicates which subject code(s) this replaces</td>
    <td>0..*</td></tr>

<tr>
    <td>erstattes-av (replaced-by<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Indicates which subject code(s) this is replaced by</td>
    <td>0..*</td>
</tr>

<tr>
    <td>omfang-totalt (extent-total<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Attribute for "fagkode" (subject code) to specify how many hours (units of 60 minutes) it is allocated for one school year.</td>
    <td>1</td>
</tr>

<tr>
    <td>omfang-vitnemaal (extent-diploma<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Attribute for "fagkode" (subject code) to specify how many hours (units of 60 minutes) which is applied to the diploma.</td>
    <td>1</td>
</tr>

<tr>
    <td>&#128721  <i>omfang-til-naa</i></td><td><i>Int</i></td>
    <td><i>Attributes that are no longer in use, but exist for some previous subject codes. This was used to indicate how many hours (60 min. units) the student has so far achieved by interrupting multi-year subjects. Today, subject codes apply for one year step at a time, and we use rather "omfang-totalt" (extent-total<sup>@eng</sup>) and "omfang-vitnemaal" (extent-diploma<sup>@eng</sup>) to express the same.</i></td>
    <td><i>1</i></td>
</tr>

<tr>
    <td><a href="#naar-kan-man-ta-eksamen">naar-kan-man-ta-eksamen</a> (when-can-you-have-exams<sup>~@eng</sup>)</td>
    <td>Object</td><td>Attribute for subject code to indicate the first and possibly last possible semester exam may occur</td>
    <td>0..1</td>
</tr>

<tr>
    <td><a href="#naar-gis-det-undervisning">naar-gis-det-undervisning (when-the-teaching-is-or-was-administered<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Subject code property to indicate first and possibly last possible semester teaching can be administered</td>
    <td>0..1</td>
    </tr>

<tr>
    <td><a href="#sensur">sensur</a> (censorship-arrangement<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>"fagkode" (subject code<sup>@eng</sup>) property to indicate whether the censorship is administered centrally or locally</td>
    <td>0..1</td>
</tr>

<tr>
    <td><a href="#oppgave">oppgave</a> (examination-arrangement<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>"fagkode" (subject code<sup>@eng</sup>) property to specify whether the exam is centrally provided, or locally provided.</td>
    <td>0..1</td>
</tr>

<tr>
    <td>tilleggsopplysninger (comments-and-annotations<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>"fagkode" (subject-code<sup>@eng</sup>) property to set administrative additional information.</td>
    <td>0..1</td>
</tr>

<tr>
    <td>bygger-paa-fag (subject-code-based-on<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Property for specifying which subject code(s) this subject code is based on</td>
    <td>0..*</td>
</tr>

<tr>
    <td>gyldig-fra (valid-from<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Subject code property to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>

<tr>
    <td>gyldig-til (valid-until<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Subject code property to indicate until which date it is valid</td>
    <td>0..1</td>
</tr>

<tr>
    <td>iso-639-2-kode (iso-639-2-code<sup>@eng</sup>)</td><td>URI</td>
    <td>subject code property for "language subjects" to indicate which language the subject is about according to the syntax http://psi.oasis-open.org/iso/639#[code]</td>
    <td>0..1</td>
</tr>

<tr>
    <td>fagtype (subject-type<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to objects (of the Grep type [[fagtype|eng_type_fagtype]]) which indicates which type(s) of subject(s) this subject code belongs to. <br> Definition of subject type:<br>"Grouping of subjects according to <a href =" https://sokeresultat.udir.no/?query=udir-1"> <i> Circular Udir-1-[a given year]</a></i>".<br>(See also <a href="https://data.udir.no/kl06/v201906/fagtyper">array of subject types</a>)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>opplaeringsnivaa (teaching-level<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>reference (s) to objects (of the Grep type [[opplaeringsnivaa|type_opplaeringsnivaa]]) which indicates which teaching-level(s) the subject code applies to.<br>(See also <a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">array of teaching-levels</a>)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>kortform (abbreviation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Abbreviation of "tittel" (title<sup>@eng</sup>)</td>
    <td>1</td>
</tr>

</table>

<a name="vurderingsordning"></a>
## 1.1. vurderingsordning

###### Beskrivelse 
Beskriver vurdering for elev og/eller privatist.<br>
Arrayet kan maksimalt bestå av to forekomster av trekkordninger, én for hver av "elevtypene" elevtype_elev og elevtype_privatist. 
###### Verdt å merke seg om elevtyper
Vi har bare to målgrupper/kandidat-typer i dag; elev og privatist. For fagkoder som har opplæring i bedrift, må elev tolkes som "lærling" og privatist som "praksiskandidat eller andre som ikke følger normalt løp". I tillegg må elev i fagkoder for voksenopplæring (fagkoder med merkelappen "for_voksenopplaering") tolkes som "deltaker".

###### Attributter, vurderingsordning
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>elevtype</td><td>URI</td><td>Angir målgruppen for vurderingsordningen, enten "http://psi.udir.no/ontologi/eksamen_vurdering_elev" eller "http://psi.udir.no/ontologi/eksamen_vurdering_privatist"</td><td>1</td></tr>
<tr><td>trekkordning</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td><td>Referanse til objekt (grep-typen trekkordning (se <a href="https://data.udir.no/kl06/v201906/trekkordninger">liste</a>)) som angir hvilken trekkordning som gjelder for fagkoden for den gitte målgruppen (elev/privatist), etter forskrift til opplæringslova – § 3-26. Trekk til eksamen (<a href="https://www.udir.no/regelverkstolkninger/opplaring/eksamen/trekkordning-ved-eksamen-for-grunnskole-og-videregaende-opplaring-udir-2-2018/">se oversikt på udir.no</a>).</td><td>0..1</td></tr>

<tr><td>type-eksamensordning</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td><td>Referanse til objekt (grep-typen eksamensordning (se <a href="https://data.udir.no/kl06/v201906/eksamensordninger">liste</a>)) som angir hvilken type eksamensordning som gjelder for målgruppen angitt i vurderingsordningen</td><td>0..1</td></tr>

<tr><td>vurderingsuttrykk</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td><td>Referanse til objekt (grep-typen vurderingsuttrykk (se <a href="https://data.udir.no/kl06/v201906/vurderingsuttrykk">liste</a>)) som skal føres for målgruppen angitt i vurderingsordningen</td><td>0..1</td></tr>

<tr><td>eksamensform-paa-vitnemaalet</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td><td>Referanse til objekt (av grep-typen eksamensform (se <a href="https://data.udir.no/kl06/v201906/eksamensformer">liste</a>)) som angir hvilken eksamensform som skal føres på vitnemålet for målgruppen angitt i vurderingsordningen</td><td>0..1</td></tr>

<tr><td>standpunktvurdering</td><td>Boolean</td><td>Boolsk verdi om vurderingsordningen skal inneholde standpunktsvurdering</td><td>1</td></tr>

<tr><td>halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO</td><td>Boolean</td><td>Egenskap for vurderingsordning uten standpunktvurdering for å angi om halvårsvurdering benyttes ved inntak til høyere trinn i videregående skole (<a href="http://vigo.no">vigo.no</a>)</td><td>1</td></tr>

<tr><td><a name="hoeyeste-nivaa"></a>hoeyeste-nivaa</td><td>Boolean</td><td>Egenskap for vurderingsordning for å angi om den representerer høyeste nivå</td><td>1</td></tr>
</table>

<a name="naar-kan-man-ta-eksamen"></a>
## 1.2. naar-kan-man-ta-eksamen

###### Beskrivelse 
Egenskap for fagkode for å angi første og eventuelt siste mulige semester det kan tas eksamen. <br>
I RDF/SPARQL er objektene nedenfor forflatet/sammenslått slik:
- <a href="http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-foerste-semester">naar-kan-man-ta-eksamen-foerste-semester</a> med verdi, f.eks. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>
- <a href="http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-foerste-semester">naar-kan-man-ta-eksamen-siste-semester</a> med verdi, f.eks. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>

###### Attributter, naar-kan-man-ta-eksamen
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td><a href="#naar-kan-man-ta-eksamen-foerste-semester">
foerste-semester</a></td><td>Referanse til objekt</td><td>Referanse og beskrivelse på første semester det kan tas eksamen </td><td>0..1</td></tr>

<tr><td><a href="#naar-kan-man-ta-eksamen-siste-semester">
foerste-semester</a></td><td>Referanse til objekt</td><td>Referanse og beskrivelse på siste semester det kan tas eksamen </td><td>0..1</td></tr>
</table>

<a name="naar-kan-man-ta-eksamen-foerste-semester"></a>
### 1.2.1 foerste-semester
###### Beskrivelse 
Egenskap for fagkode for å angi første semester det kan tas eksamen
###### Attributter, foerste-semester
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Vår 2008"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuelt semester</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuelt semester til grep-typen "[[semester|type_semester]]" (se <a href="https://data.udir.no/kl06/v201906/semester">liste</a>) </td><td>1</td></tr>
</table>


<a name="naar-kan-man-ta-eksamen-siste-semester"></a>
### 1.2.2 siste-semester
###### Beskrivelse 
Egenskap for fagkode for å angi siste semester det kan tas eksamen
###### Attributter, siste-semester
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Vår 2008"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuelt semester</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuelt semester til grep-typen "[[semester|type_semester]]" (se <a href="https://data.udir.no/kl06/v201906/semester">liste</a>) </td><td>1</td></tr>
</table>


<a name="naar-gis-det-undervisning"></a>
## 1.3. naar-gis-det-undervisning

###### Beskrivelse 
Egenskap for fagkode for å angi første og eventuelt siste semester det kan gis undervisning.<br>
I RDF/SPARQL er objektene nedenfor forflatet/sammenslått slik:
- <a href="http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-foerste-semester">naar-gis-det-undervisning-foerste-semester</a> med verdi, f.eks. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>
- <a href="http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-foerste-semester">naar-gis-det-undervisning-siste-semester</a> med verdi, f.eks. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>

###### Attributter, naar-gis-det-undervisning
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td><a href="#naar-gis-det-undervisning-foerste-semester">
foerste-semester</a></td><td>Referanse til objekt</td><td>Referanse og beskrivelse på første semester det kan gis undervisning</td><td>0..1</td></tr>

<tr><td><a href="#naar-gis-det-undervisning-siste-semester">
siste-semester</a></td><td>Referanse til objekt</td><td>Referanse og beskrivelse på siste semester det kan gis undervisning</td><td>0..1</td></tr>
</table>

<a name="naar-gis-det-undervisning-foerste-semester"></a>
### 1.3.1 foerste-semester
###### Beskrivelse 
Egenskap for fagkode for å angi første semester det kan gis undervisning
###### Attributter, foerste-semester
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Høst 2008"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuelt semester</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuelt semester til grep-typen "[[semester|type_semester]]" (se <a href="https://data.udir.no/kl06/v201906/semester">liste</a>) </td><td>1</td></tr>
</table>


<a name="naar-gis-det-undervisning-siste-semester"></a>
### 1.3.2 siste-semester
###### Beskrivelse 
Egenskap for fagkode for å angi siste semester det kan gis undervisning
###### Attributter, siste-semester
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Høst 2008"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuelt semester</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuelt semester til grep-typen "[[semester|type_semester]]" (se <a href="https://data.udir.no/kl06/v201906/semester">liste</a>) </td><td>1</td></tr>
</table>




<a name="sensur"></a>
## 1.4 sensur
###### Beskrivelse 
Egenskap for fagkode for å angi om sensuren er administrert sentralt eller lokalt
###### Attributter, sensur
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Lokal" eller "Sentral"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuell sensur.<br>Enten "http://psi.udir.no/kl06/sensur_lokal" eller "http://psi.udir.no/kl06/sensur_sentral"
</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuelt semester til grep-typen "[[sensur|type_sensur]]" (ingen liste)</td><td>1</td></tr>
</table>

<a name="oppgave"></a>
## 1.5 oppgave
###### Beskrivelse 
Egenskap for fagkode for å angi om eksamen er sentralt gitt, eller lokalt gitt
###### Attributter, sensur
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Lokal" eller "Sentral"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuell oppgave.<br>Enten "http://psi.udir.no/kl06/oppgave_lokal" eller "http://psi.udir.no/kl06/oppgave_sentral"
</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuelt semester til grep-typen "[[oppgave|type_oppgave]]" (ingen liste)</td><td>1</td></tr>
</table>