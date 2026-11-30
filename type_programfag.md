> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[programfag]]
> - English version: [[programfag|eng_type_programfag]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="programfag"></a>
# 1. programfag
###### Beskrivelse 
faglig del av en læreplan (LK06) som beskriver ett av flere fag i læreplanen, brukt i stedet for hovedområder

**Merknad:** Ingen LK06-læreplan har både programfag og hovedområder: 179 av 594 har programfag-kapittel («Beskrivelse av programfagene»), og de øvrige 415 har hovedområder. En læreplan med programfag har typisk to til tre (f.eks. «Nyanlegg» og «Drift og vedlikehold» i ADI2-01). Typen har 454 forekomster.

Merk at programfag kan ha underliggende hovedområder.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/programfag">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/programfag/PF66
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "PF66",
  "uri": "http://psi.udir.no/kl06/PF66",
  "url-data": "https://data.udir.no/kl06/v201906/programfag/PF66",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Mekanisk arbeid"
    },
    "…"
  ],
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "<p class=\"grep\">Programfaget omfatter planlegging av arbeidsoppgaver, valg av materialer, tilvirking og monter…"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/programfag",
  …
}
```

###### I SPARQL
Grep-typen er `u:programfag` (`http://psi.udir.no/ontologi/kl06/programfag`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:programfag ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, programfag

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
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
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Beskrivelse av programfaget hvis programfaget ikke har underliggende hovedområder</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="underliggende-hovedomraader">underliggende-hovedomraader</a></td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[hovedomraade|type_hovedomraade]]) for å angi underliggende hovedområder</td>
    <td>0..*</td>
</tr>
</table>

<a name="underliggende-hovedomraader"></a>
## 1.1 underliggende-hovedomraader
###### Beskrivelse 
Referanse(r) til hovedområdene som ligger under programfaget.

###### Attributter, underliggende-hovedomraader
<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Egenskap som angir rekkefølgen når hovedområdet listes sammen med andre</td>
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
    <td><a href="gyldighet">gyldighet</a></td>
    <td>Objekt</td>
    <td>Angir gyldighetsinformasjon for referansen til hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "hovedomraade"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om hovedområdet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</table>

<a name="gyldighet"></a>
### 1.1.1. gyldighet
###### Beskrivelse 
Egenskap for referansen til hovedområdet for å angi når den er gyldig.

###### Attributter, gyldighet
<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td><a href="gyldig-fra">gyldig-fra</a></td>
    <td>Objekt</td>
    <td><a href="wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">datostempel</a></td>
    <td>1</td>
</tr>
<tr>
    <td><a href="gyldig-til">gyldig-til</a></td>
    <td>Objekt</td>
    <td><a href="wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">datostempel</a></td>
    <td>1</td>
</tr>
</table>