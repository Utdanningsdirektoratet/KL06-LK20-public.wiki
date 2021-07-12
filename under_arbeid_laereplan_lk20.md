<a name="laereplan_lk20"></a>
# Læreplan (LK20), attributter og tilhørende typer (og deres egenskaper) 

###### Versjon: v201906
###### Status for dette dokumentet: Under arbeid

## Innholdsfortegnelse
1.	[Modeller](#modeller)  
	* 	1.1. [Læreplan &#40;LK20&#41;](#laereplan_lk20) 
		*	1.1.1. [Om faget](#lpomfagetkapittel)  
		* 	1.1.2. [Kompetansemål](#lpkompetansemaalkapittel)
		*  	1.1.3. [Vurdering](#lpvurderingkapittel)
	* 	1.2. [Kjerneelement](#kjerneelement)
	*  	1.3. [Tverrfaglig tema](#tverrfagligtema)
	*  	1.4. [Grunnleggende ferdighet](#grunnleggendeferdighet)
	*  	1.5. [Kompetansemålsett](#kompetansemaalsett)
	*  	1.6. [Kompetansemål](#kompetansemaal)
	*  	1.7. [Verb](#verb)
2. [Spesielle datatyper, fellesklasser og regler](#spesielledatatyperogregler)
	*	2.1. [Språkkoder](#spraakkoder)
	* 	2.2. [Tidsstempel](#tidsstempel)
	* 	2.3. <a href="#spraakversjonerttekst">Språkversjonert tekst</a>
	*	2.4. <a href="#forskriftstekst">Forskriftstekst</a>
	* 	2.5. <a href="#referanse">Referanse</a>
	*  	2.6. <a href="#gyldighet">Gyldighet</a>

<a name="modeller"></a>
## 1. Modeller
**laereplan_lk20**<br>
Læreplan (både LK06 og LK20) er en av de mest sentrale elementene i Grep. Nedenfor har vi forsøkt å illustrere dette ved en graf som viser typen læreplan (LK20) i kontekst av tilhørende typer (kjerneelementer, grunnleggende ferdigheter, kompetansemålsett, kompetansemål og verb), men også hvordan læreplan-delen av Grep er koblet mot den administrative delen av Grep via kompetansemålsett og opplæringsfag (som er veien å gå for f.eks. finne tilhørende fagkoder, tilbudsstrukturen m.m..<br>
![Illustrasjon: Grep som grafer (forenklet)](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/Grep_som_grafer.png)<br>
Legg merke til at kompetansemålene i laereplan_lk20 ligger rett under kompetansemålsettene, i motsetning til under det som i laereplan (LK06) ble kalt hovedområder. Se LK06-modellen nedenfor. I LK20 sorteres kompetansemålene direkte under kompetansemålsettet. I tillegg er det referanser til de tre typer elementene under "om faget"; kjerneelementer, tverrfaglige temaer og grunnleggende ferdigheter. Husk at et kompetansemål kan være koblet til alt fra ingen til ett eller flere av disse tre typene av gangen. For eksepel kan ett kompetansemål være koblet til to kjerneelementer, ingen tverrfaglige temaer og alle grunnleggende ferdigheter.

**laereplan (LK06)** (til sammenligning)<br>
Modellen for laereplan (LK06) var litt annerledes, og beskrives forenklet i illustrasjonen nedenfor. Legg spesielt merke til at disse har et ekstra nivå, "HO" (hovedomraade) som fungerte som en beholder for kompetansemålene i en gitt læreplan, mens i laereplan_lk20 ligger kompetansemålene direkte under kompetansemålsettet.<br>
![Illustrasjon: Læreplan LK06 og øvrig Grep som grafer (forenklet)](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/LK06-graf.png)<br>
<a name="laereplan_lk20"></a>
### 1.1. Læreplan (LK20)

###### Beskrivelse
Læreplan for fag er et element som uttrykker den samlede kompetansen en elev, lærling eller lærekandidat skal ha etter endt opplæring på et gitt nivå/trinn i ett eller flere fag.

Læreplaner for fag inneholder tre hoveddeler:

* <a href="#lpomfagetkapittel">om faget</a>
* <a href="#lpkompetansemaalkapittel">kompetansemål</a>
* <a href="#lpvurderingkapittel">vurdering</a>

###### Attributter, laereplan_lk20

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for læreplan.</td><td>1</td></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator for læreplan.</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator for læreplan.</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om læreplan.</td><td>1</td></tr>

<tr><td>tittel</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Tittel på læreplan.</td><td>1..*</td></tr>

<tr><td>kortform</td><td>Array</td><td>Array av kortform av tittel på læreplan.</td><td>1..*</td></tr>

<tr><td>grep-type</td><td>URI</td><td>Angir typen til fagfornyet læreplan (LK20 og LK20S).</td><td>1</td></tr>

<tr><td>status</td><td>URI</td><td>Angir om læreplan er "publisert" (er gjeldende/gyldig) eller "utgått".</td><td>1</td></tr>

<tr><td>sist-endret</td><td><a href="#tidsstempel">Tidsstempel</td><td>Angir når det sist ble gjort endringer i datagrunnlaget til læreplan.</td><td>1</td></tr>

<tr><td>fastsettelsesinformasjon</td><td>Objekt</td><td>Fastsettelsesinformasjonen omfatter tidspunktet for fastsettelsen av læreplanen, språkversjonert tekst som beskriver hvem som har fastsatt den, samt hvilket språk læreplanen er fastsatt på.</td><td>1</td></tr>

<tr><td>fagtype</td><td>Array</td><td>Angir hvilke(n) <a href="https://data.udir.no/kl06/v201906/fagtyper">fagtype</a> læreplanen er. For læreplaner for gjennomgående fag (både grunnskole og videregående), vil det angis to fagtyper: fagtype_grunnskolefag og fagtype_fellesfag)</td><td>1..*</td></tr>

<tr><td>tilgjengelige-spraak</td><td>Array</td><td>Array av språk læreplanen er tilgjenglig på.</td><td>1..*</td></tr>

<tr><td>opplaeringsnivaa</td><td>Array</td><td>Array av <a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">opplæringsnivåer</a> læreplanen gjelder for. For læreplaner for gjennomgående fag (både grunnskole og videregående), vil det angis to opplæringsnivåer: opplaeringsnivaa_grunnskole og opplaeringsnivaa_videregaaende.</td><td>1..*</td></tr>

<tr><td>ordforklaringer</td><td>Array</td><td>Array av tilhørende orforklaringer</td><td>0..*</td></tr>

<tr><td>gyldighetsperiode</td><td>Objekt</td><td>Objekt med språkversjonerte verdier for overskriften &quot;gjelder fra&quot; og &quot;gjelder til&quot; og med dato (<a href="#tidsstempel">tidsstempel</a>) for respektive.</td><td>1</td></tr>

<tr><td>erstatter</td><td>Array</td><td>Referanse til læreplan(er) denne erstatter.</td><td>0..*</td></tr>

<tr><td>erstattes-av</td><td>Array</td><td>Referanse til læreplan(er) som erstatter denne.</td><td>0..*</td></tr>

<tr><td>siste-eksamen</td><td><a href="#tidsstempel">Tidsstempel</a></td><td>Egenskap for læreplan for å angi siste mulige dato det kan tas eksamen.</td><td>0..1</td></tr>

<tr><td>merkelapper</td><td>Array</td><td>Array av referanser til merkelapper.</td><td>0..*</td></tr>

<tr><td><a href="#lpomfagetkapittel">om-faget-kapittel</a></td><td>Objekt</td><td>Korte beskrivelser av fagets relevans, fagets kjerneelementer og korte fagspesifikke tekster om verdier og prinsipper i overordnet del, tverrfaglige temaer og grunnleggende ferdigheter.</td><td>1</td></tr>

<tr><td><a href="#lpkompetansemaalkapittel">kompetansemaal-kapittel</a></td><td>Objekt</td><td>Kompetansemålene i faget beskriver hva eleven eller lærlingen skal mestre etter endt opplæring på bestemte årstrinn.</td><td>1</td></tr>

<tr><td><a href="#lpvurderingkapittel">vurdering-kapittel</a></td><td>Objekt</td><td>Sluttvurderingen omfatter trinn for standpunktvurdering, vurderingsuttrykk og eventuell eksamensordning for elever og fag- eller svenneprøve for lærlinger. Sluttvurderingen uttrykker også vurderingsuttrykk og eksamensordning for privatister i fag i videregående opplæring.</td><td>1</td></tr>

<tr><td><a href="#lpvurderingsordninger-kapittel">vurderingsordninger-kapittel</a></td><td>Objekt</td><td>Sluttvurderingen omfatter trinn for standpunktvurdering, vurderingsuttrykk og eventuell eksamensordning for elever og fag- eller svenneprøve for lærlinger. Sluttvurderingen uttrykker også vurderingsuttrykk og eksamensordning for privatister i fag i videregående opplæring.</td><td>1</td></tr>

<tr><td>tilleggsopplysninger</td><td>Array</td><td>Array av språkversjonert tekst for tilleggsopplysninger.</td><td>0..*</td></tr>
</table>

<a name="lpomfagetkapittel"></a>
#### 1.1.1. Om faget-kapittel

###### Beskrivelse 
Korte beskrivelser av fagets relevans, verdier og prinsipper (disse opptrer som hvert sitt avsnitt i teksten under overskriften &quot;Fagets relevans og sentrale verdier&quot;), kjerneelementer, samt tverrfaglige temaer og grunnleggende ferdigheter &mdash; alle under kapittelet &quot;Om faget&quot;. 

###### Attributter, om-faget-kapittel

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kapittelet <i>Om faget</i>.</td><td>1..*</td></tr>

<tr><td><a href="#lpfagetsrelevansogverdier">fagets-relevans-og-verdier</a></td><td>Objekt</td><td>Består av avsnittene &quot;fagets-relevans&quot; og &quot;fverdier-og-prinsipper&quot;.</td><td>1</td></tr>

<tr><td><a href="#lpkjerneelementerifaget">kjerneelementer-i-faget</a></td><td>Objekt</td><td>Beskriver de mest sentrale begrepene, kunnskapsområdene, tenkemåtene, metodene og uttrykksformene i faget.</td><td>1</td></tr>

<tr><td><a href="#lptverrfagligetemaerifaget">tverrfaglige-temaer-i-faget</a></td><td>Objekt</td><td>Beskriver hvilke av de tre temaene <i>folkehelse og livsmestring</i>, <i>demokrati og medborgerskap</i> og <i>bærekraftig utvikling</i> som er aktuelle i faget.</td><td>1</td></tr>

<tr><td><a href="#lpgrunnleggendeferdigheterifaget">grunnleggende-ferdigheter-i-faget</a></td><td>Objekt</td><td>Beskriver hvordan forstå de grunnleggende ferdighetene som del av kompetansen i faget og som redskap for læring i faget.</td><td>1</td></tr>
</table>

<a name="lpfagetsrelevansogverdier"></a>
##### 1.1.1.1. Fagets relevans og verdier

###### Attributter, fagets-relevans-og-verdier

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Fagets relevans og verdier</i>.</td><td>1..*</td></tr>

<tr><td>fagets-relevans</td><td>Objekt</td><td>Beskriver på hvilke måter faget er relevant for den enkelte eleven eller lærlingen, og på hvilke måter faget er relevant i et bredt samfunns- og arbeidslivsperspektiv.</td><td>1</td></tr>

<tr><td>verdier-og-prinsipper</td><td>Objekt</td><td>Beskriver hvordan verdier og prinsipper i overordnet del er synliggjort i faget.</td><td>1</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for <i>Fagets relevans</i>. </td><td>0..*</td></tr>
</table>


<a name="lpfagetsrelevans"></a>
##### 1.1.1.1.1. Fagets relevans

###### Attributter, fagets-relevans

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskriver på hvilke måter faget er relevant for den enkelte eleven eller lærlingen, og på hvilke måter faget er relevant i et bredt samfunns- og arbeidslivsperspektiv.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer. </td><td>0..*</td></tr>
</table>

<a name="lpverdierogprinsipper"></a>
##### 1.1.1.1.2. Verdier og prinsipper

###### Attributter, verdier-og-prinsipper

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskriver hvordan verdier og prinsipper i overordnet del er synliggjort i faget.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer. </td><td>0..*</td></tr>
</table>

<a name="lpkjerneelementerifaget"></a>
##### 1.1.1.2. Kjerneelementer i faget

###### Attributter, kjerneelementer-i-faget

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Kjerneelementer i faget.</i></td><td>1..*</td></tr>

<tr><td><a href="#lpkjerneelementer">kjerneelementer</a></td><td>Array</a></td><td>Beskriver og refererer til de mest sentrale begrepene, kunnskapsområdene, tenkemåtene, metodene og uttrykksformene i faget.</td><td>1..*</td></tr>
</table>

<a name="lpkjerneelementer"></a>
##### 1.1.1.2.1. Kjerneelementer

###### Attributter, kjerneelementer

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kjerneelement.</i></td><td>1..*</td></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av kjerneelement.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for kjerneelementet.</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#kjerneelement">Kjerneelement</a></td><td>Referanse til kjerneelement.</td><td>1</td></tr>
</table>

<a name="lptverrfagligetemaerifaget"></a>
##### 1.1.1.3. Tverrfaglige temaer i faget
Tverrfaglige temaer er ordnet på følgende måte i læreplandokumentet:<br>
Først et overskriftsobjekt for kapittelet i læreplanteksten, deretter et array av tekstobjekter for hvert tverrfaglig tema som forekommer i læreplanen. Hvert av disse tekstobjektene har hver sine referanser til respektive forekomster av den "globale" typen 'tverrfaglig_tema_lk20' (grep-type). Med andre ord – tekstobjektet i læreplanen handler om hvordan det aktuelle tverrfaglige temaet er løst i denne læreplanen, og peker videre til den generelle forekmsten av typen 'tverrfaglig_tema_lk20' (se <a href="https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20">liste over forekomster</a>) som kan brukes av alle læreplaner som referanse. Dette er løst på samme måte for <a href="#lpgrunnleggendeferdigheterifaget">Grunnleggende ferdigheter</a>.
###### Attributter, tverrfaglige-temaer-i-faget

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Tverrfaglige temaer i faget.</i></td><td>1..*</td></tr>

<tr><td><a href="#lptverrfagligetemaer">tverrfaglige-temaer</a></td><td>Array</td><td>Beskriver og refererer til hvilke av de tre tverrfaglige temaene <i>folkehelse og livsmestring</i>, <i>demokrati og medborgerskap</i> og <i>bærekraftig utvikling</i> som er aktuelle i faget.</td><td>0..*</td></tr>
</table>
<comment>
<a name="lptverrfagligetemaer"></a>
##### 1.1.1.3.1. Tverrfaglige temaer

###### Attributter, tverrfaglige-temaer

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til tverrfaglig tema.</i></td><td>1..*</td></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av tverrfaglig tema.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for tverrfaglig tema.</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#tverrfagligtema">Tverrfaglig tema</a></td><td>Referanse til tverrfaglig tema.</td><td>1</td></tr>
</table>

<a name="lpgrunnleggendeferdigheterifaget"></a>
##### 1.1.1.4. Grunnleggende ferdigheter i faget
Grunnleggende ferdigheter er ordnet på følgende måte i læreplandokumentet:<br>
Først et overskriftsobjekt for kapittelet i læreplanteksten, deretter et array av tekstobjekter for hver grunnleggende ferdighet som forekommer i læreplanen. Hvert av disse tekstobjektene har hver sine referanser til respektive forekomster av den "globale" typen 'grunnleggende_ferdighet_lk20' (grep-type). Med andre ord – tekstobjektet i læreplanen handler om hvordan den aktuelle grunnleggende ferdigheten er løst i denne læreplanen, og peker videre til den generelle forekmsten av typen 'grunnleggende_ferdighet_lk20' (se <a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">liste over forekomster</a>) som kan brukes av alle læreplaner som referanse. Dette er løst på samme måte for <a href="#lptverrfagligetemaer">Tverrfaglige temaer</a>.
###### Attributter, grunnleggende-ferdigheter-i-faget

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Grunnleggende ferdigheter i faget.</i></td><td>1..*</td></tr>

<tr><td><a href="#lpgrunnleggendeferdigheter">grunnleggende-ferdigheter</a></td><td>Array</td><td>Beskriver og refererer til hvordan forstå de grunnleggende ferdighetene som del av kompetansen i faget og som redskap for læring i faget.</td><td>1..*</td></tr>
</table>

<a name="lpgrunnleggendeferdigheter"></a>
##### 1.1.1.4.1. Grunnleggende ferdigheter

###### Attributter, grunnleggende-ferdigheter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til grunnleggende ferdighet.</i></td><td>1..*</td></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av grunnleggende ferdighet.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for grunnleggende ferdighet.</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#grunnleggendeferdighet">Grunnleggende ferdighet</a></td><td>Referanse til grunnleggende ferdighet.</td><td>1</td></tr>
</table>

<a name="lpkompetansemaalkapittel"></a>
#### 1.1.2. Kompetansemål kapittel

###### Beskrivelse 

Kompetansemålene i faget beskriver hvilken kompetanse en elev eller lærling skal ha oppnådd etter endt opplæring på et gitt nivå eller trinn.

###### Attributter, kompetansemaal-kapittel

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kapittelet <i>Kompetansemål</i>.</i></td><td>1..*</td></tr>

<tr><td><a href="#lpkompetansemaalsett">kompetansemaalsett</a></td><td>Array</td><td>Sett med kompetansemål gruppert etter bestemte årstrinn.</i></td><td>1..*</td></tr>
</table>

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

<a name="lpvurderingkapittel"></a>
#### 1.1.3. Vurdering kapittel

###### Beskrivelse 

Sluttvurderingen omfatter trinn for standpunktvurdering, vurderingsuttrykk og eventuell eksamensordning for elever og fag- eller svenneprøve for lærlinger. Sluttvurderingen uttrykker også vurderingsuttrykk og eksamensordning for privatister i fag i videregående opplæring.

**Læreplangruppene skal vurdere og komme med anbefalinger om sluttvurdering i faget innenfor rammene av dagens sluttvurderingsordninger.**

###### Attributter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
</table>

<a name="kjerneelement"></a>
### 1.2. Kjerneelement

###### Beskrivelse
...

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
</table>

<a name="tverrfagligtema"></a>
### 1.3. Tverrfaglig tema

###### Beskrivelse
...

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
</table>

<a name="grunnleggendeferdighet"></a>
### 1.4. Grunnleggende ferdighet

###### Beskrivelse
...

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
</table>

<a name="kompetansemaalsett"></a>
### 1.5. Kompetansemålsett

###### Beskrivelse
...

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
</table>

<a name="kompetansemaal"></a>
### 1.6. Kompetansemål

###### Beskrivelse
...

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
</table>

<a name="verb"></a>
### 1.7. Verb

###### Beskrivelse
...

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
</table>

<a name="spesielledatatyperogregler"></a>
## 2. Spesielle datatyper, fellesklasser og regler

<a name="spraakkoder"></a>
### 2.1. Språkkoder

###### Beskrivelse
Språkkoder er i henhold til ISO 639-2 og ISO 639-3, alfa-3-kode (tre bokstaver). 

<a name="tidsstempel"></a>
### 2.2. Tidsstempel

###### Beskrivelse

Tidsstempel er i henhold til ISO 8601 ("yyyy-mm-ddThh:mm:ss[.mmmmmmm]").

<a name="spraakversjonerttekst"></a>
### 2.3. Språkversjonert tekst

###### Beskrivelse
Språkversjonert tekst.

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>spraak</td><td>URI/String</td><td>...</td><td>1</td></tr>

<tr><td>verdi</td><td>String</td><td>...</td><td>1</td></tr>
</table>

###### Eksempel
```
{
	"spraak": "default",
	"verdi": "Læreplan i matematikk fellesfag"
}.
{
	"spraak": "http://data.udir.no/kl06/nob",
	"verdi": "Læreplan i matematikk fellesfag"
}
```

<a name="forskriftstekst"></a>
### 2.4. Forskriftstekst

###### Beskrivelse
Språkversjonert forskriftstekst.<br>
Det boolske attributtet (når det er satt til "true") angir at objektet det forekommer i har status som forskrift. Læreplanene i Kunnskapsløftet KL06 og LK20, samt LK06S og LK20S (samisk) har status som forskrift til Opplæringsloven. De tekstobjektene som ikke har denne merkingen, er ikke en del av forskriften, men er redaksjonell hjelp og støtte til å forså læreplanen. Disse har ikke merking med boolsk "false" – vi merker kun de objektene med boolsk "true".

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>tekst</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>1..*</td></tr>

<tr><td>forskrift</td><td>Boolean</td><td>...</td><td>1</td></tr>
</table>

###### Eksempel
```
{
	"tekst": [
		{
			"spraak": "default",
			"verdi": "Læreplan i matematikk fellesfag"
		},
		{
			"spraak": "http://data.udir.no/kl06/nob",
			"verdi": "Læreplan i matematikk fellesfag"
		}
	],
	"forskrift": true
}
```

<a name="referanse"></a>
### 2.5. Referanse

###### Beskrivelse
...

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon</td><td>1</td></tr>

<tr><td>tittel</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a>/String</td><td>Tittel</td><td>1..*</td></tr>
</table>

###### Eksempel
```
{
	"kode": "K1",
	"uri": "http://test-psi.udir.no/kl06/K1",
	"url-data": "http://test-data.udir.no/kl06/K1",
	"tittel": [
		{
			"spraak": "default",
			"verdi": "ordne og sortere gjenstandar ut frå ulike eigenskapar og diskutere om dette kan gjerast på fleire måtar"
		},
		{
			"spraak": "http://test-data.udir.no/kl06/nob",
			"verdi": "ordne og sortere gjenstandar ut frå ulike eigenskapar og diskutere om dette kan gjerast på fleire måtar"
		}
	]
}

{
	"kode": "KE2",
	"uri": "http://test-psi.udir.no/kl06/KE2",
	"url-data": "http://test-data.udir.no/kl06/KE2",
	"tittel": "Utforsking og problemløsing"
}
```

<a name="gyldighet"></a>
### 2.6. Gyldighet

###### Beskrivelse
... 

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>gyldig-fra</td><td><a href="#tidsstempel">Tidsstempel</a></td><td>...</td><td>1</td></tr>

<tr><td>gyldig-til</td><td><a href="#tidsstempel">Tidsstempel</a></td><td>...</td><td>0..1</td></tr>
</table>

###### Eksempel
```
{
	"gyldig-fra": "2015-08-01T00:00:00",
	"gyldig-til": "2018-08-01T00:00:00"
}
```

<a name="eksempler"></a>