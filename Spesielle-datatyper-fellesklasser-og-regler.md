> Denne siden er en del av [[Mer i dybden]]
> 
Her har vi samlet det vi har kalt spesielle datatyper, fellesklasser og regler for å kunne effektivisere REST-dokumentasjonen som du finner listet opp i venstre kolonne på siden _[[Liste over alle typene i Grep]]_, slik at vi ikke trenger å gjenta dette over alt. Vi tenker dette også forenkler lesingen av dokumentene. 

Hvis du har forslag til en enda bedre måte å organisere denne dokumentasjonen på, er vi takknemlig om du [[tar kontakt med oss|Ta kontakt med oss]].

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
```json
{
	"spraak": "default",
	"verdi": "Læreplan i matematikk fellesfag"
},
{
	"spraak": "http://data.udir.no/kl06/nob",
	"verdi": "Læreplan i matematikk fellesfag"
}
```

<a name="forskriftstekst"></a>
### 2.4. Forskriftstekst

###### Beskrivelse
Språkversjonert forskriftstekst.<br>
Det boolske attributtet (når det er satt til "true") angir at objektet det forekommer i har status som forskrift i læreplandokumentene. Læreplanene i Kunnskapsløftet KL06 og LK20, samt LK06S og LK20S (samisk) har status som forskrift til Opplæringsloven. De tekstobjektene som ikke har denne merkingen, er ikke en del av forskriften, men er redaksjonell hjelp og støtte til å forså læreplanen. Disse har ikke merking med boolsk "false" – vi merker kun de objektene med boolsk "true".<br>
Se også "[[Forskrift]]" fra [[Ordliste]].

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>tekst</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>...</td><td>1..*</td></tr>

<tr><td>forskrift</td><td>Boolean</td><td>...</td><td>1</td></tr>
</table>

###### Eksempel
```json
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
<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om objektet det refereres til</td><td>1</td></tr>
<tr><td>tittel</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a>/String</td><td>Tittel</td><td>1..*</td></tr>
<tr><td>gyldighet</td><td>gyldighet</td><td>Objekt med "gydlig-fra" og "gyldig-til" som angir gyldighet for referansen/koblingen</td><td>1</td></tr>
<tr><td>id</td><td>UUID eller URI</td><td>Globalt unik identifikator</td><td>1</td></tr>
<tr><td>grep-type</td><td>URI</td><td>Angir hvilken type i Greps datamodell det refererte objektet er</td><td>1</td></tr>
<tr><td>status</td><td>URI</td><td>Angir om det refererte objektet er "publisert" (er gjeldende/gyldig) eller "utgått".</td><td>1</td></tr>
</table>
Merk at noen referanseobjekter kan mangle "gyldighet" der den ikke er aktuell.

###### Eksempel
```json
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


<a name="juksereferanse"></a>
#### 2.5.1 Referansevariant uten egentlig type

###### Beskrivelse
Noen referanser ligner på referanser i avsnittet over ved at de har egenkapene ```uri``` og ```grep-type```, men mangler ```ulr-data```. Disse kjennestegnes også ved at de mangler [[uri-oppslag]]. I stedet er det som ville vært forventet som verdien til foekomsten av typen, erstattet med et språkversjonert tekstobjekt (array med objekter med egenskapene ```spraak``` og ```verdi```). Se eksempelet nedenfor.

###### Attributter
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>tittel</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a>/String</td><td>beskrivelse</td><td>1..*</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir en URI til grep-type</td><td>1</td></tr>


</table>

###### Eksempel fra programomraade, programomraade-type
```json
"programomraade-type": {
	"beskrivelse": [
		{
			"spraak": "nob",
			"verdi": "Bedrift(Lærling)"
		},
		{	"spraak": "default",
			"verdi": "Bedrift(Lærling)"
		}
	],
	"uri": "http://psi.udir.no/kl06/programomraadetype_bedrift",
	"grep-type": "http://psi.udir.no/ontologi/kl06/programomraadetype"
},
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
```json
{
	"gyldig-fra": "2015-08-01T00:00:00",
	"gyldig-til": "2018-08-01T00:00:00"
}
```