> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[læreplan]]
> - English version: [[laereplan_lk20|eng_type_laereplan_lk20]]

<a name="laereplan_lk20"></a>
# Læreplan (LK20), attributter og tilhørende typer (og deres egenskaper) 

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/laereplaner-lk20">json-array</a>.

Se også: [laereplan](type_laereplan) (LK06)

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
	* 	2.3. [Språkversjonert tekst](#spraakversjonerttekst)
	*	2.4. [Forskriftstekst](#forskriftstekst)
	* 	2.5. [Referanse](#referanse)
	*  	2.6. [Gyldighet](#gyldighet)

<a name="modeller"></a>
## 1. Modeller
**laereplan_lk20**<br>
Læreplan (både LK06 og LK20) er en av de mest sentrale elementene i Grep. Nedenfor har vi forsøkt å illustrere dette ved en graf som viser typen læreplan (LK20) i kontekst av tilhørende typer (kjerneelementer, grunnleggende ferdigheter, kompetansemålsett, kompetansemål og verb), men også hvordan læreplan-delen av Grep er koblet mot den administrative delen av Grep via kompetansemålsett og opplæringsfag (som er veien å gå for f.eks. finne tilhørende fagkoder, tilbudsstrukturen m.m.).<br>
![Illustrasjon: Grep som grafer (forenklet)](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/Grep_som_grafer.png)<br>
Legg merke til at kompetansemålene i laereplan_lk20 ligger rett under kompetansemålsettene, i motsetning til under det som i laereplan (LK06) ble kalt hovedområder. Se LK06-modellen nedenfor. I LK20 sorteres kompetansemålene direkte under kompetansemålsettet. I tillegg er det referanser til de tre typer elementene under "om faget"; kjerneelementer, tverrfaglige temaer og grunnleggende ferdigheter. Husk at et kompetansemål kan være koblet til alt fra ingen til ett eller flere av disse tre typene av gangen. For eksempel kan ett kompetansemål være koblet til to kjerneelementer, ingen tverrfaglige temaer og alle grunnleggende ferdigheter.

**laereplan (LK06)** (til sammenligning)<br>
Modellen for laereplan (LK06) var litt annerledes, og beskrives forenklet i illustrasjonen nedenfor. Legg spesielt merke til at disse har et ekstra nivå, "HO" (hovedomraade) som fungerte som en beholder for kompetansemålene i en gitt læreplan, mens i laereplan_lk20 ligger kompetansemålene direkte under kompetansemålsettet.<br>
![Illustrasjon: Læreplan LK06 og øvrig Grep som grafer (forenklet)](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/LK06-graf.png)<br>
<a name="laereplan_lk20"></a>
### 1.1. Læreplan (LK20)

###### Beskrivelse
digital representasjon i Grep av en læreplan etter Kunnskapsløftet (LK20)

**Merknad:** Teknisk utgave i Grep av overbegrepet [[udir:Laereplan|udir_Laereplan]]. Se [[Overbegrep under Udir-navnerommet]] for hva overbegrepene er. LK20 kalles også fagfornyelsen.

Læreplaner for fag inneholder tre hoveddeler:

* <a href="#lpomfagetkapittel">om faget</a>
* <a href="#lpkompetansemaalkapittel">kompetansemål</a>
* <a href="#lpvurderingkapittel">vurdering</a>

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "NOR01-08",
  "uri": "http://psi.udir.no/kl06/NOR01-08",
  "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08",
  "tittel": {
    "tekst": [
      {
        "spraak": "default",
        "verdi": "Læreplan i norsk"
      },
      "…"
    ],
    "forskrift": true
  },
  "grep-type": "http://psi.udir.no/ontologi/kl06/laereplan_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "laereplanstruktur": {
    "kode": "laereplanstruktur_1",
    "url-data": "https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_1",
    "tittel": "Vanlig"
  },
  "fastsettelsesinformasjon": {
    "fastsatt-spraak": {
      "kode": "nob",
      "url-data": "https://data.udir.no/kl06/v201906/spraak/nob",
      "tittel": "Bokmål"
    },
    …
  },
  "tilgjengelige-spraak": [
    {
      "kode": "eng",
      "url-data": "https://data.udir.no/kl06/v201906/spraak/eng",
      "tittel": "Engelsk"
    },
    "… 3 i alt"
  ],
  "erstatter": [
    {
      "kode": "NOR01-07",
      "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-07",
      "tittel": "Læreplan i norsk"
    }
  ],
  "kompetansemaal-kapittel": {
    "kompetansemaalsett": [
      {
        "kode": "KV1107",
        "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV1107",
        "tittel": "Kompetansemål og vurdering 2. trinn"
      },
      "… 9 i alt"
    ],
    …
  }
}
```

###### I SPARQL
Grep-typen er `u:laereplan_lk20` (`http://psi.udir.no/ontologi/kl06/laereplan_lk20`). Gjeldende LK20-læreplaner med tittel:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?lp a u:laereplan_lk20 ;
      u:kode ?kode ;
      u:tittel ?tittel ;
      u:status <https://data.udir.no/kl06/v201906/status/status_publisert> .
  FILTER(lang(?tittel) = "default")
} ORDER BY ?kode
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, laereplan_lk20

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for læreplan.</td><td>1</td></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator for læreplan.</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator for læreplan.</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om læreplan.</td><td>1</td></tr>

<tr><td>tittel</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Tittel på læreplan.</td><td>1</td></tr>

<tr><td>kortform</td><td>Array</td><td>Array av kortform av tittel på læreplan.</td><td>1..*</td></tr>

<tr><td>grep-type</td><td>URI</td><td>Angir typen til fagfornyet læreplan (LK20 og LK20S).</td><td>1</td></tr>

<tr><td>status</td><td>URI</td><td>Angir om læreplan er "publisert" (er gjeldende/gyldig) eller "utgått".</td><td>1</td></tr>

<tr><td>sist-endret</td><td><a href="#tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til læreplan.</td><td>1</td></tr>

<tr><td>fastsettelsesinformasjon</td><td>Objekt</td><td>Fastsettelsesinformasjonen omfatter tidspunktet for fastsettelsen av læreplanen, språkversjonert tekst som beskriver hvem som har fastsatt den, samt hvilket språk læreplanen er fastsatt på.</td><td>1</td></tr>

<tr><td>fagtype</td><td>Array</td><td>Angir hvilke(n) <a href="https://data.udir.no/kl06/v201906/fagtyper">fagtype</a> læreplanen er. For læreplaner for gjennomgående fag (både grunnskole og videregående), vil det angis to fagtyper: fagtype_grunnskolefag og fagtype_fellesfag.</td><td>1..*</td></tr>

<tr><td>tilgjengelige-spraak</td><td>Array</td><td>Referanse(r) til objekt(er) (av typen [[spraak|type_spraak]]) som angir hvilke språk læreplanen er tilgjengelig på.</td><td>1..*</td></tr>

<tr><td>opplaeringsnivaa</td><td>Array</td><td>Array av <a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">opplæringsnivåer</a> læreplanen gjelder for. For læreplaner for gjennomgående fag (både grunnskole og videregående), vil det angis to opplæringsnivåer: opplaeringsnivaa_grunnskole og opplaeringsnivaa_videregaaende.</td><td>1..*</td></tr>

<tr><td>ordforklaringer</td><td>Array</td><td>Array av tilhørende ordforklaringer.</td><td>0..*</td></tr>

<tr><td>gyldighetsperiode</td><td>Objekt</td><td>Objekt med språkversjonerte verdier for overskriften &quot;gjelder fra&quot; og &quot;gjelder til&quot; og med dato (<a href="#tidsstempel">tidsstempel</a>) for respektive.</td><td>1</td></tr>

<tr><td>erstatter</td><td>Array</td><td>Referanse til læreplan(er) denne erstatter.</td><td>0..*</td></tr>

<tr><td>erstattes-av</td><td>Array</td><td>Referanse til læreplan(er) som erstatter denne.</td><td>0..*</td></tr>

<tr><td>laereplanstruktur</td><td>Objekt</td><td>Referanse til objekt (av typen [[laereplanstruktur|type_laereplanstruktur]]) som angir om læreplanen er &quot;vanlig&quot; (<code>laereplanstruktur_1</code>, strukturert etter årstrinn/fag) eller &quot;modulstrukturert&quot; (<code>laereplanstruktur_2</code>, strukturert etter angitte moduler). Alle LK20-læreplaner har en verdi (se [[GREPF-2141]] og [[Modulstrukturerte læreplaner]])</td><td>1</td></tr>

<tr><td>opprinnelige-planer</td><td>Array</td><td>Referanse til læreplan(er) (av typen [[laereplan_lk20|type_laereplan_lk20]]) som en modulstrukturert læreplan er laget fra, altså hvor kompetansemål er hentet fra (se egenskapen &quot;hentet-fra&quot; på [[kompetansemaal_lk20|type_kompetansemaal_lk20]]). Tomt array for læreplaner som ikke er modulstrukturerte (se [[GREPF‐2096]])</td><td>0..*</td></tr>

<tr><td>siste-eksamen</td><td><a href="#tidsstempel">Tidsstempel</a></td><td>Egenskap for læreplan for å angi siste mulige dato det kan tas eksamen.</td><td>0..1</td></tr>

<tr><td>merkelapper</td><td>Array</td><td>Array av referanser til merkelapper.</td><td>0..*</td></tr>

<tr><td><a href="#lpomfagetkapittel">om-faget-kapittel</a></td><td>Objekt</td><td>Korte beskrivelser av fagets relevans, fagets kjerneelementer og korte fagspesifikke tekster om verdier og prinsipper i overordnet del, tverrfaglige temaer og grunnleggende ferdigheter.</td><td>1</td></tr>

<tr><td><a href="#lpkompetansemaalkapittel">kompetansemaal-kapittel</a></td><td>Objekt</td><td>Kompetansemålene i faget beskriver hva eleven eller lærlingen skal mestre etter endt opplæring på bestemte årstrinn.</td><td>1</td></tr>

<tr><td><a href="#lpvurderingkapittel">vurderingsordning-kapittel</a></td><td>Objekt</td><td>Sluttvurderingen omfatter trinn for standpunktvurdering, vurderingsuttrykk og eventuell eksamensordning for elever og fag- eller svenneprøve for lærlinger. Sluttvurderingen uttrykker også vurderingsuttrykk og eksamensordning for privatister i fag i videregående opplæring. Se også egen artikkel om [[vurderingsordninger-kapittel]]</td><td>1</td></tr>

<tr><td><a href="#lpvurderingsordninger-kapittel">vurderingsordninger-kapittel</a></td><td>Objekt</td><td>Sluttvurderingen omfatter trinn for standpunktvurdering, vurderingsuttrykk og eventuell eksamensordning for elever og fag- eller svenneprøve for lærlinger. Sluttvurderingen uttrykker også vurderingsuttrykk og eksamensordning for privatister i fag i videregående opplæring. Se også egen artikkel om [[vurderingsordninger-kapittel]]</td><td>1</td></tr>

<tr><td>tilleggsopplysninger</td><td>Array</td><td>Array av språkversjonert tekst for tilleggsopplysninger.</td><td>0..*</td></tr>
</table>

<a name="lpomfagetkapittel"></a>
#### 1.1.1. Om faget-kapittel

###### Beskrivelse 
Korte beskrivelser av fagets relevans, verdier og prinsipper (disse opptrer som hvert sitt avsnitt i teksten under overskriften &quot;Fagets relevans og sentrale verdier&quot;), kjerneelementer, samt tverrfaglige temaer og grunnleggende ferdigheter &mdash; alle under kapittelet &quot;Om faget&quot;. 

###### Attributter, om-faget-kapittel

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kapittelet <i>Om faget</i>.</td><td>1</td></tr>

<tr><td><a href="#lpfagetsrelevansogverdier">fagets-relevans-og-verdier</a></td><td>Objekt</td><td>Består av avsnittene &quot;fagets-relevans&quot; og &quot;verdier-og-prinsipper&quot;.</td><td>1</td></tr>

<tr><td><a href="#lpkjerneelementerifaget">kjerneelementer-i-faget</a></td><td>Objekt</td><td>Beskriver de mest sentrale begrepene, kunnskapsområdene, tenkemåtene, metodene og uttrykksformene i faget.</td><td>1</td></tr>

<tr><td><a href="#lptverrfagligetemaerifaget">tverrfaglige-temaer-i-faget</a></td><td>Objekt</td><td>Beskriver hvilke av de tre temaene <i>folkehelse og livsmestring</i>, <i>demokrati og medborgerskap</i> og <i>bærekraftig utvikling</i> som er aktuelle i faget.</td><td>1</td></tr>

<tr><td><a href="#lpgrunnleggendeferdigheterifaget">grunnleggende-ferdigheter-i-faget</a></td><td>Objekt</td><td>Beskriver hvordan forstå de grunnleggende ferdighetene som del av kompetansen i faget og som redskap for læring i faget.</td><td>1</td></tr>
</table>

<a name="lpfagetsrelevansogverdier"></a>
##### 1.1.1.1. Fagets relevans og verdier

###### Attributter, fagets-relevans-og-verdier

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Fagets relevans og verdier</i>.</td><td>1</td></tr>

<tr><td>fagets-relevans</td><td>Objekt</td><td>Beskriver på hvilke måter faget er relevant for den enkelte eleven eller lærlingen, og på hvilke måter faget er relevant i et bredt samfunns- og arbeidslivsperspektiv.</td><td>1</td></tr>

<tr><td>verdier-og-prinsipper</td><td>Objekt</td><td>Beskriver hvordan verdier og prinsipper i overordnet del er synliggjort i faget.</td><td>1</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for <i>Fagets relevans</i>. </td><td>0..*</td></tr>
</table>


<a name="lpfagetsrelevans"></a>
##### 1.1.1.1.1. Fagets relevans

###### Attributter, fagets-relevans

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>beskrivelse</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Beskriver på hvilke måter faget er relevant for den enkelte eleven eller lærlingen, og på hvilke måter faget er relevant i et bredt samfunns- og arbeidslivsperspektiv.</td><td>1</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer. </td><td>0..*</td></tr>
</table>

<a name="lpverdierogprinsipper"></a>
##### 1.1.1.1.2. Verdier og prinsipper

###### Attributter, verdier-og-prinsipper

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>beskrivelse</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Beskriver hvordan verdier og prinsipper i overordnet del er synliggjort i faget.</td><td>1</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer. </td><td>0..*</td></tr>
</table>

<a name="lpkjerneelementerifaget"></a>
##### 1.1.1.2. Kjerneelementer i faget

###### Attributter, kjerneelementer-i-faget

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Kjerneelementer i faget.</i></td><td>1</td></tr>

<tr><td><a href="#lpkjerneelementer">kjerneelementer</a></td><td>Array</a></td><td>Beskriver og refererer til de mest sentrale begrepene, kunnskapsområdene, tenkemåtene, metodene og uttrykksformene i faget.</td><td>1..*</td></tr>
</table>

<a name="lpkjerneelementer"></a>
##### 1.1.1.2.1. Kjerneelementer

###### Attributter, kjerneelementer

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kjerneelement.</i></td><td>1</td></tr>

<tr><td>beskrivelse</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av kjerneelement.</td><td>1</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for kjerneelementet.</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#kjerneelement">Kjerneelement</a></td><td>Referanse til kjerneelement.</td><td>1</td></tr>
</table>

<a name="lptverrfagligetemaerifaget"></a>
##### 1.1.1.3. Tverrfaglige temaer i faget
Tverrfaglige temaer er ordnet på følgende måte i læreplandokumentet:<br>
Først et overskriftsobjekt for kapittelet i læreplanteksten, deretter et array av tekstobjekter for hvert tverrfaglig tema som forekommer i læreplanen. Hvert av disse tekstobjektene har hver sine referanser til respektive forekomster av den "globale" typen 'tverrfaglig_tema_lk20' (grep-type). Med andre ord – tekstobjektet i læreplanen handler om hvordan det aktuelle tverrfaglige temaet er løst i denne læreplanen, og peker videre til den generelle forekomsten av typen 'tverrfaglig_tema_lk20' (se <a href="https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20">liste over forekomster</a>) som kan brukes av alle læreplaner som referanse. Dette er løst på samme måte for <a href="#lpgrunnleggendeferdigheterifaget">Grunnleggende ferdigheter</a>.
###### Attributter, tverrfaglige-temaer-i-faget

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Tverrfaglige temaer i faget.</i></td><td>1</td></tr>

<tr><td><a href="#lptverrfagligetemaer">tverrfaglige-temaer</a></td><td>Array</td><td>Beskriver og refererer til hvilke av de tre tverrfaglige temaene <i>folkehelse og livsmestring</i>, <i>demokrati og medborgerskap</i> og <i>bærekraftig utvikling</i> som er aktuelle i faget.</td><td>0..*</td></tr>
</table>
<a name="lptverrfagligetemaer"></a>
##### 1.1.1.3.1. Tverrfaglige temaer

###### Attributter, tverrfaglige-temaer

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til tverrfaglig tema.</i></td><td>1</td></tr>

<tr><td>beskrivelse</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av tverrfaglig tema.</td><td>1</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for tverrfaglig tema.</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#tverrfagligtema">Tverrfaglig tema</a></td><td>Referanse til tverrfaglig tema.</td><td>1</td></tr>
</table>

<a name="lpgrunnleggendeferdigheterifaget"></a>
##### 1.1.1.4. Grunnleggende ferdigheter i faget
Grunnleggende ferdigheter er ordnet på følgende måte i læreplandokumentet:<br>
Først et overskriftsobjekt for kapittelet i læreplanteksten, deretter et array av tekstobjekter for hver grunnleggende ferdighet som forekommer i læreplanen. Hvert av disse tekstobjektene har hver sine referanser til respektive forekomster av den "globale" typen 'grunnleggende_ferdighet_lk20' (grep-type). Med andre ord – tekstobjektet i læreplanen handler om hvordan den aktuelle grunnleggende ferdigheten er løst i denne læreplanen, og peker videre til den generelle forekomsten av typen 'grunnleggende_ferdighet_lk20' (se <a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">liste over forekomster</a>) som kan brukes av alle læreplaner som referanse. Dette er løst på samme måte for <a href="#lptverrfagligetemaer">Tverrfaglige temaer</a>.
###### Attributter, grunnleggende-ferdigheter-i-faget

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Grunnleggende ferdigheter i faget.</i></td><td>1</td></tr>

<tr><td><a href="#lpgrunnleggendeferdigheter">grunnleggende-ferdigheter</a></td><td>Array</td><td>Beskriver og refererer til hvordan forstå de grunnleggende ferdighetene som del av kompetansen i faget og som redskap for læring i faget.</td><td>1..*</td></tr>
</table>

<a name="lpgrunnleggendeferdigheter"></a>
##### 1.1.1.4.1. Grunnleggende ferdigheter

###### Attributter, grunnleggende-ferdigheter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til grunnleggende ferdighet.</i></td><td>1</td></tr>

<tr><td>beskrivelse</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av grunnleggende ferdighet.</td><td>1</td></tr>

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

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kapittelet <i>Kompetansemål</i>.</i></td><td>1</td></tr>

<tr><td><a href="type_kompetansemaalsett_lk20">kompetansemaalsett</a></td><td>Array av <a href="#referanse">referanser</td><td>Sett med kompetansemål som gjelder for et angitt sett med årstrinn eller nivå</i></td><td>1..*</td></tr>
</table>

<a name="lpvurderingsordningkapittel"></a>
#### 1.1.3.a Vurderingsordning-kapittel
###### Beskrivelse 
**Status november 2026:** Denne varianten (a) forekommer ikke lenger i dataene. Alle LK20-læreplaner har variant b, som er beskrevet i [1.1.3.b Vurderingsordninger-kapittel](#lpvurderingsordningerkapittel).

Denne delen kommer ut i dataene på to ulike måter, men med prinsipielt samme meningsinnhold. Den første varianten (denne) er den opprinnelige, mens den andre er beskrevet nedenfor (se [1.1.3.b Vurderingsordninger-kapittel](#lpvurderingsordningerkapittel)). Grunnen til at vi har to varianter, er at like etter at vi gikk ut med de første publiserte læreplanene i LK20, fikk vi pålegg om å dele opp teksten med overskrifter som støtter tilgjengelighetskrav. For ikke å bryte kontrakten i v201906, har vi derfor valgt å heller legge ut begge variantene. Den versjonen som støtter tilgjengelighetskrav er altså 1.1.3.b som er beskrevet nedenfor.

Beskrivelse-objektet i vurderingsordning-kapittelet består av et språkversjonert array av forskriftstekst. Innholdet i "tekst": kan potensielt være delt opp i følgende fire &lt;p&gt;-avsnitt som handler om
- standpunktvurdering
- eksamen for elever
- eksamen for privatister
- sluttvurdering

Sluttvurderingen omfatter trinn for standpunktvurdering, vurderingsuttrykk og eventuell eksamensordning for elever og fag- eller svenneprøve for lærlinger. Sluttvurderingen uttrykker også vurderingsuttrykk og eksamensordning for privatister i fag i videregående opplæring.

**Vurderingsordningene er under revidering, og vi vil digitalisere  dette ytterligere (mer data-sentrisk og mindre prosa) når struktur og innhold er fastsatt.**<br><br>
Se også mer om vurdering under [Fagkoder](type_fagkode).
###### Attributter, vurderingsordning-kapittel

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kapittelet <i>Vurderingsordning</i>.</i></td><td>1</td></tr>

<tr><td>beskrivelse</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av vurderingsordninger for de ulike målgruppene for faget.</td><td>1</td></tr>
</table>


<a name="lpvurderingsordningerkapittel"></a>
#### 1.1.3.b Vurderingsordninger-kapittel
###### Beskrivelse 
Denne delen kommer ut i dataene på to ulike måter, men med prinsipielt samme meningsinnhold. Den nye varianten (denne) er beskrevet nedenfor, mens den opprinnelige er beskrevet i forrige avsnitt (se [1.1.3.a Vurderingsordning-kapittel](#lpvurderingsordningkapittel)). Grunnen til at vi har to varianter, er at like etter at vi gikk ut med de første publiserte læreplanene i LK20, fikk vi pålegg om å dele opp teksten med overskrifter som støtter tilgjengelighetskrav. For ikke å bryte kontrakten i v201906, har vi derfor valgt å heller legge ut begge variantene. Den versjonen som støtter tilgjengelighetskrav er altså denne som er beskrevet nedenfor.

Beskrivelsen kan potensielt være delt opp i følgende fire språkversjonerte objekter (med hver sin overskrift og beskrivelse), der "overskrift" kan være:
- Standpunktvurdering
- Eksamen for elever
- Eksamen for privatister
- Sluttvurdering

Sluttvurderingen omfatter trinn for standpunktvurdering, vurderingsuttrykk og eventuell eksamensordning for elever og fag- eller svenneprøve for lærlinger. Sluttvurderingen uttrykker også vurderingsuttrykk og eksamensordning for privatister i fag i videregående opplæring.

###### Attributter, vurderingsordninger-kapittel
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kapittelet <i>Vurderingsordning</i>.</i></td><td>1</td></tr>

<tr><td>vurderingsordninger</td><td>Array av <a href="#lpvurderingsordninger">Vurderingsordninger</a> (objekter)</a></td><td>Objektene i arrayet detaljeres videre i neste tabell.</td><td>1..*</td></tr>
</table>


<a name="lpvurderingsordninger"></a>
#### 1.1.3.b.1 Vurderingsordninger
###### Attributter, vurderingsordninger
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til den aktuelle vurderingsordningen i kapittelet <i>Vurderingsordning</i>.</td><td>1</td></tr>

<tr><td>beskrivelse</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av den aktuelle vurderingsordningen.</td><td>1</td></tr>
</table>

Alle LK20-læreplaner i Grep bruker nå denne varianten (variant b). Variant a forekommer ikke lenger i dataene (kontrollert november 2026: ingen av de 516 LK20-læreplanene har den). Tabellen for variant a er beholdt som dokumentasjon.

Vurderingsordningene er under revidering, og vi vil digitalisere  dette ytterligere (mer data-sentrisk og mindre prosa) når struktur og innhold er fastsatt.

I RDF/SPARQL er innholdet i vurderingsordningen flatet ut til egenskapene vurderingsordning-standpunkt, vurderingsordning-eksamen-elev, vurderingsordning-eksamen-privatist, vurderingsordning-eksamen-deltaker, vurderingsordning-modulvurdering og vurderingsordning-sluttvurdering. I RDF/SPARQL og annen datasentrisk bruk av Grep er ikke prosa like viktig siden meningsinnholdet av denne delen er bedre uttrykt via data fra det administrative kodeverket (fagkoder, opplæringsfag og programområder som er relatert til læreplanen).

Les mer om vurdering under [Fagkoder](type_fagkode).





<a name="spesielledatatyperogregler"></a>
## 2. Spesielle datatyper, fellesklasser og regler
<a href="spesielle-datatyper-fellesklasser-og-regler">Se egen artikkel om spesielle datatyper, fellesklasser og regler</a> som det blant annet er referert til i tabellene over.