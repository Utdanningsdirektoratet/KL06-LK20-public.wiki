> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[hovedområde]]
> - English version: [[hovedomraade|eng_type_hovedomraade]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="hovedomraade"></a>
# 1. hovedomraade
###### Beskrivelse 
del av en læreplan (LK06) som deler det faglige innholdet inn i logiske blokker <a href="https://data.udir.no/kl06/v201906/hovedomraader">Se liste over forekomster av hovedområder</a>.

Legg merke til at denne typen ikke har egenskapen 'status', siden statusen følger tilhørende læreplans status. Vi har i REST heller ikke baklengs-referanse til tilhørende læreplan. Ta heller utgangspunkt i læreplanens referanse til de ulike hovedområdene (dette kan løses enklelt gjennom SPARQL-spørringer, f.eks som i <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20*%20where%20%7B%20%0A%09d%3AHO1520%20%5Eu%3Ahovedomraader-i-kontekst-av-kompetansemaalsett%2Fu%3Atilhoerer-laereplan%20%3Flp%0A%7D%20limit%20100%20%0A%23%20Forklaring%3A%0A%23%20%5E%20%3D%20reversert%20referanse%0A%23%20%2F%20%3D%20skilletegn%20for%20property%20path%0A%23%20d%3AHO1520%20%3D%20psi%20til%20et%20gitt%20hovedomr%C3%A5de%20(du%20kan%20bytte%20ut%20denne%20til%20en%20variabel%20i%20ditt%20system)">denne spørringen</a>)

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/hovedomraader/HO830
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "HO830",
  "uri": "http://psi.udir.no/kl06/HO830",
  "url-data": "https://data.udir.no/kl06/v201906/hovedomraader/HO830",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Produksjon"
    },
    "…"
  ],
  "beskrivelse": [
    {
      "spraak": "nno",
      "verdi": "<p class=\"grep\">Hovudområdet handlar om overflatebehandling av ubehandla og behandla underlag, både utvendig og innvendig. Det omfattar også vurdering av eigenskapar, tilstand og bruksområde for underlaga. Val og bruk av verktøy og materiale inngår også i hovudområdet. Helse, miljø og tryggleik og kvalitetssikring står sentralt.   </p>"
    }
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/hovedomraade",
  …
}
```

###### I SPARQL
Grep-typen er `u:hovedomraade` (`http://psi.udir.no/ontologi/kl06/hovedomraade`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:hovedomraade ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, hovedomraade

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th></tr>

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
    <td>1</td></tr>
<tr>
<td>uri</td>
    <td>URI</td>
    <td>Globalt URL-basert unik identifikator for hovedområdet</td>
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
    <td>hovedområdets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "hovedomraade"</td>
    <td>1</td></tr>
<tr>
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Beskrivelse av hovedområdet</td>
    <td>0..*</td></tr>
<tr>
    <td>underliggende-hovedomraader</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Array av eventuelle hovedområder som ligger under dette hierarkisk (i bruk unntaksvis).<br>
    Følger vanlig referanse-metode, men har i tillegg et rekkefølgestatement for å angi hvor i rekkefølgen det refererte hovedområdet er i forhold til de andre i arrayet.
    </td>
    <td>0..*</td>
</tr>
</table>