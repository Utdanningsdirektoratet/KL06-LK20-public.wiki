<a name="lpkompetansemaalsett"></a>
##### 1.1.2.1. Kompetansemålsett
###### Beskrivelse 
Kompetansemålsett er et sett med kompetansemål som gjelder for et angitt sett med årstrinn eller nivå.

###### Attributter, kompetansemaalsett

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for kompetansemålsett.</td><td>1</td></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator for kompetansemålsett.</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator for kompetansemålsett.</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om kompetansemålsett.</td><td>1</td></tr>

<tr><td>grep-type</td><td>URI</td><td>Angir typen til kompetansemålsett.</td><td>1</td></tr>

<tr><td>tittel</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Tittel på kompetansemålsettt.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

<tr><td>maal-for-kompetansemaalene-overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>....</td><td>1</td></tr>

<tr><td><a href="#lpkompetansemaal">kompetansemaal</a></td><td>Array</td><td>Beskriver hva eleven eller lærlingen skal mestre etter endt opplæring på bestemte årstrinn.</td><td>1..*</td></tr>

<tr><td><a href="#lpfagspesifikkomtaleomvurdering">fagspesifikk-omtale-om-vurdring</a></td><td>Array</td><td>....</td><td>1..*</td></tr>

<tr><td><a href="#lpetterfag">etter-fag</a></td><td>Array</td><td>....</td><td>1..*</td></tr>

<tr><td>etter-aarstrinn</td><td>Array av <a href="#referanse">Referanse</a> til Årstrinn</td><td>....</td><td>1..*</td></tr>

<tr><td>benyttes-paa-aarstrinn</td><td>Array av <a href="#referanse">Referanse</a> til Årstrinn</td><td>....</td><td>1..*</td></tr>

<tr><td>rekkefoelge</td><td>Integer</td><td>....</td><td>1</td></tr>

</table>

<a name="lpkompetansemaal"></a>
##### 1.1.2.1.1. Kompetansemål

###### Beskrivelse 

Beskriver hva eleven eller lærlingen skal mestre etter endt opplæring på bestemte årstrinn.

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for kompetansemål.</td><td>1</td></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator for kompetansemål.</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator for kompetansemål.</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om kompetansemål.</td><td>1</td></tr>

<tr><td>tittel</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Tittel på kompetansemål.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

<tr><td><a href="#tilknyttedetverrfagligetema">tilknyttede-tverrfaglige-tema</a></td><td>Array</td><td>...</td><td>0..*</td></tr>

<tr><td><a href="#tilknyttedekjerneelementer">tilknyttede-kjerneelementer</a></td><td>Array</td><td>...</td><td>0..*</td></tr>

<tr><td><a href="#tilknyttedegrunnleggendeferdigheter">tilknyttede-grunnleggende-ferdigheter</a></td><td>Array</td><td>...</td><td>0..*</td></tr>

<tr><td><a href="#tilknyttedeverb">tilknyttede-verb</a></td><td>Array</td><td>...</td><td>0..*</td></tr>

<tr><td><a href="#tilknyttedekompetansemaaliannenplan">tilknyttede-kompetansemaal-i-annen-plan</a></td><td>Array</td><td>...</td><td>0..*</td></tr>

<tr><td><a href="#tilknyttedekjerneelementeriannenplan">tilknyttede-kjerneelementer-i-annen-plan</a></td><td>Array</td><td>...</td><td>0..*</td></tr>

<tr><td><a href="#byggerpaa">bygger-paa</a></td><td>Array</td><td>...</td><td>0..*</td></tr>

<tr><td><a href="#sammesom">samme-som</a></td><td>Array</td><td>...</td><td>0..*</td></tr>

<tr><td>rekkefoelge</td><td>Integer</td><td>...</td><td>1</td></tr>
</table>

<a name="tilknyttedetverrfagligetema"></a>
##### 1.1.2.1.1.1. Tilknyttede tverrfaglige tema

###### Beskrivelse 

...

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#tverrfagligtema">Tverrfaglig tema</a></td><td>...</td><td>1</td></tr>
</table>

<a name="tilknyttedekjerneelementer"></a>
##### 1.1.2.1.1.2. Tilknyttede kjerneelementer

###### Beskrivelse 

...

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#kjerneelement">Kjerneelement</a></td><td>...</td><td>1</td></tr>
</table>

<a name="tilknyttedegrunnleggendeferdigheter"></a>
##### 1.1.2.1.1.3. Tilknyttede grunnleggende ferdigheter

###### Beskrivelse 

...

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#grunnleggendeferdighet">Grunnleggende ferdighet</a></td><td>...</td><td>1</td></tr>
</table>

<a name="tilknyttedeverb"></a>
##### 1.1.2.1.1.4. Tilknyttede verb

###### Beskrivelse 

...

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#verb">Verb</a></td><td>...</td><td>1</td></tr>
</table>

<a name="tilknyttedekompetansemaaliannenplan"></a>
##### 1.1.2.1.1.5. Tilknyttede kompetansemål i annen plan

###### Beskrivelse 

...

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#kompetansemaal">Kompetansemål</a></td><td>...</td><td>1</td></tr>
</table>

<a name="tilknyttedekjerneelementeriannenplan""></a>
##### 1.1.2.1.1.6. Tilknyttede kjerneelementer i annen plan

###### Beskrivelse 

...

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#kjerneelement">Kjerneelement</a></td><td>...</td><td>1</td></tr>
</table>

<a name="byggerpaa"></a>
##### 1.1.2.1.1.7. Bygger på

###### Beskrivelse 

...

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#kompetansemaal">Kompetansemål</a></td><td>...</td><td>1</td></tr>
</table>

<a name="sammesom"></a>
##### 1.1.2.1.1.8. Samme som

###### Beskrivelse 

...

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#kompetansemaal">Kompetansemål</a></td><td>...</td><td>1</td></tr>
</table>





<a name="lpetterfag"></a>
##### 1.1.2.1.3. Etter fag

###### Beskrivelse 

...

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator for fag.</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator for fag.</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om fag.</td><td>1</td></tr>

<tr><td>tittel</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Tittel på fag.</td><td>1..*</td></tr>

<tr><td>status</td><td>URI</td><td>Angir om fag er "publisert" (er gjeldende/gyldig) eller "utgått"..</td><td>1</td></tr>

<tr><td>gyldighet</td><td><a href="#gyldighet">Gyldighet</a></td><td>...</td><td>1</td></tr>

</table>


<a name="lpfagspesifikkomtaleomvurdering"></a>
##### 1.1.2.1.2. Fagspesifikk omtale om vurdering

###### Beskrivelse 

Uttrykker hva elevene/lærlingene samlet sett skal vurderes etter. Utformes for hvert trinn det er angitt kompetansemål for.

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til <i>Fagspesifikk omtale om vurdering.</i></td><td>1..*</td></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>...</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>0..*</td></tr>

</table>